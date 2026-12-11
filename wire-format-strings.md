---
title: "Wire format & strings"
---

# Wire format & strings

[Project page](./) · [How to read these notes](how-to-read.html)

Notes on the frame and dispatch layer of the client and on how it encodes strings, written in November 2026 from my test implementation for the Taiwanese client (*鐵影特攻 Online*). Conventions, evidence labels and the DLL versions the addresses refer to are in [How to read these notes](how-to-read.html).

**Conclusions only: no server code, no raw logs, no network addresses.**

---

## 1. Wire and dispatch

### 1.1 Frame
- 16-byte header: +0x00 u32 checksum, +0x04 u16 sequence, +0x06 u16 total frame length **including** the header, +0x0C u32 opcode. All header fields big-endian. Body from +0x10, fields almost always little-endian.
- The bytes after the checksum are obfuscated with a keystream taken from a CRC32 table (`0x10869358`), and the key changes after the handshake. The receive loop is around `0x107f8e50`–`0x107f8ff7`; it byte-swaps the length at +0x06 (`0x107f8f93`–`0x107f8f9d`) before checking it. If a server already talks to the client, it has this part right; I mention it only so you can find the loop.
- **Frame length limit: 0x400 bytes, header included.** `0x107f8fad cmp eax, 0x400` / `ja`. A longer frame fails the check, is never consumed, and **every later packet on that connection stalls**: no disconnect, no error, the client just stops reacting. Every list packet has to be split under this limit. DLL; tested in-game (a 36-record `ItemInfo_SN` of 1296 bytes froze the login; split into packets of at most 28 records it worked).
- Lengths the client builds itself are exact, not rounded. For example the card exchange request is `0x13 + 4 × count` bytes (`ZDispatchCard::Exchange_CQ`, `0x107c77d0`). Don't assume client frames are padded.
- My test implementation pads most server→client frames with zeros to a multiple of 16 bytes, and the handlers I have looked at read fixed offsets and ignore trailing zeros. I have no case where padding broke a packet, but I also have not checked every handler for an exact-length test, so if a packet does nothing, try the exact length.

### 1.2 System messages
`0x00020080`–`0x00020084` (handshake, handshake response, time sync, keepalive, acknowledge) never reach a `ZDispatch*` class. The client sends keepalive `0x00020083` every 10 s (test log, many connections).

### 1.3 Dispatchers and scenes
- The client has 14 `ZDispatch*` classes. Each has a `Check(scene)` that sets an enable byte at `this+4`, and every handler tests that byte first, so a packet that arrives in the wrong scene is dropped silently. DLL:

  | Dispatcher | Enabled in | `Check` body |
  |---|---|---|
  | `ZDispatchWaiting` | scene 1 | `0x107f0790` |
  | `ZDispatchAccount` | scene 2 | `0x107c01d0` |
  | `ZDispatchLobby` | scene 4 | `0x107e38d0` |
  | `ZDispatchRoom` | scene 5 or 6 | `0x107e9eb0` |
  | `ZDispatchGame` | scene 6 | `0x107d4bf0` |
  | `ZDispatchGate` | any non-zero scene | `0x107dc140` |
  | `ZDispatchHangar` | any non-zero scene | `0x107dd3f0` |
  | `ZDispatchPostbox` | any non-zero scene | `0x107e63e0` |

  Account, Lobby, Gate, Hangar and Postbox first test `GIsClient` (import at `0x1091b884`) and stay disabled when it is 0, i.e. on a dedicated host. I have not written up the other six dispatchers' checks.
- **The same opcode can be handled by two dispatchers, and it then means two things.** `Game_Info_SN 0x00222111` has a `ZDispatchWaiting` handler (scene 1, dedicated host) and a `ZDispatchGame` handler (scene 6). `0x00230112` is `Timeout_SN` in battle ([Battles & multiplayer, section 2](battles-multiplayer.html#2-in-battle)) and nothing the lobby handles. Always check the scene together with the opcode.
- **When two enabled dispatchers know an opcode, the one registered first wins.** The dispatcher list is appended to and walked in order (`0x107a1800`, loop at `0x107aa56a`). In the lobby (scene 4), `0x00220101` / `0x00220102` go to `ZDispatchGate`'s handlers (`Server_Add_SN` body `0x107dca40`), never to `ZDispatchLobby`'s handler for the same numbers. DLL.
- **An opcode no dispatcher knows does nothing.** `0x00250103`, `0x00420118`, `0x00220502`, `0x00220506`, `0x00260122` and `0x00230103` have no server→client handler; sending them had no visible effect. A missing entry in the dispatch table does not prove the client never *sends* that number: `0x00230103` is `Respawn_CN` and `0x00260122` is `Tutorial_End_CN`, both client→server. Note also that `0x0025xxxx` is all `ZDispatchCard`, not battle; battle lives in `0x0022xxxx`, `0x0023xxxx` and `0x0042xxxx`.

### 1.4 Names, replies and failure popups
- Suffixes: `CQ` client request, `SA` server answer, `SN` server notification, `CN` client notification, `SQ` server query, `CA` client answer. In most pairs I have checked, the SA is the CQ opcode + 1 (`Enter_CQ 0x00220231` → `Enter_SA 0x00220232`, `Team_Change_CQ 0x00220311` → `Team_Change_SA 0x00220312`), but treat that as a habit of the protocol, not a rule.
- Most SAs (and some SNs) start with u16 status + u32 reserved; all zero means success.
- **Failure popups.** On a non-zero status the client calls `Event_Call` (`0x10728d50`). It first compares the reserved value with a fixed list of named keys (compare chain `0x10728dc7`–`0x10728f6b`); on a miss it falls back at `0x10728f99` and passes the reserved value on as `0x%08X`. The popup (`ZGameMainMenu/ZPopup_Notify.uc:306-325`, `MakeError`) then looks that hex string up as a popup message key in `ZNetwork.twt`. If the key exists, its text is shown; if not, the event's own failure text is shown with `Code` / `Origin` / `Error` lines. So you can pick any message the client already has by sending its key as the reserved value. Examples: `0x00a302b1` wrong room password and `0x00A30223` / `0x00A30222` start refused ([Battles & multiplayer, 1.3](battles-multiplayer.html#13-when-the-start-cant-go-ahead)), both tested in-game. On the login screen I send `0x00002712` (wrong account or password) and `0x00002711` (no such account); their texts are in `ZNetwork.twt`, but I have only read that path, not captured those two popups on screen.

### 1.5 Connections
- Two TCP connections in a normal session: the login / gate server (port 9211 by default) and the game server (30907 by default). The client keeps the same game-server connection across battles and map changes; it does **not** reconnect when the map changes. Test log: in 175 logs, every one of 846 game-server connections with a `Login_Again_CQ` was preceded by a full login on 9211, and one connection carried 24 consecutive battles. (An older note of mine said the client reconnects on every map change; that came from a frame bug on my side.)
- If the server drops the game-server connection, the client does not reconnect by itself. Keep per-account state somewhere that survives a new connection, but keep "already sent on this connection" flags on the connection.

---

## 2. String encoding

### 2.1 Per packet, not global
There is no single string encoding. Each handler decides, and I check the DLL for each field.

| Packet / field | Encoding | Evidence |
|---|---|---|
| `Room_Name_SN 0x0022021a` | ANSI (handler `0x107ea7d0` calls `winToUNICODE` at `0x107ea847`). UTF-16LE shows only the first character. | DLL; tested in-game |
| `User_Name_SN 0x00220421` (room) body+0x1B nickname, max 25 | ANSI (`0x107eb0ce` → `winToUNICODE`) | DLL; tested in-game |
| `Invite_User_Default_SN 0x00220113` (room) record+0x11 name | ANSI (`0x107ef11c`, `winGetSizeUNICODE` / `winToUNICODE`) | DLL; tested in-game with ASCII names only |
| `Together_SN 0x00221112` server address field | ANSI, 16 bytes | DLL `0x107d02d0` |
| `Gift_List_SN 0x00310302` title / body / sender | ANSI (title at `0x107e870f`) | DLL |
| `Enter_CQ 0x00220231` and `Password_Change_CQ 0x0022021b` passwords, `Create_CQ 0x00220201` room name and password | ANSI, written by the client through `winToANSI` (helper `0x107e37e0`) | DLL |
| `User_Default_SN 0x00220233`, `Game_User_SN 0x00222112` nicknames | single-byte text; I have only sent ASCII here | test log |
| Room / in-game chat | the client's own 258-byte body; echo it unchanged | tested in-game |

### 2.2 "ANSI" means the client's current code page
- `Core.dll winToUNICODE` (`0x1015e260`) is `MultiByteToWideChar(GLangCodePage_BD, 0, src, -1, dst, n)`; the code page comes from the global `GLangCodePage_BD` (`Core.dll 0x10218738`), not from a fixed value. DLL.
- **Candidate:** that global follows the player's current keyboard layout. I saw correct Chinese text turn into Latin-1 mojibake after the player switched to an English layout, on a gift title. One observation; I have not traced the writer of the global. Note what input language was active when you test Chinese strings.
- **For a Taiwanese client, encode with cp950, not iconv-lite's `big5`.** iconv-lite's `big5` is Big5-HKSCS: for 53 characters that both tables encode, the bytes differ, and the client draws the HKSCS form as a blank. Example: 「起」 is `b0 5f` in cp950 and `8f fe` in iconv-lite `big5`. Tested in-game (a clan name containing 起 showed blank until I switched to cp950).
- **Mixed scripts are not possible with a stock client.** Because every ANSI field is converted with one code page, a Korean name cannot be shown correctly on a Taiwanese client (or the other way round), whatever the server sends. Showing names across languages needs a change on the client side.

### 2.3 Text keys instead of text
- **Gift titles.** In `Gift_List_SN 0x00310302`, only TypeCode `LG` goes through `Postbox_Gift_Convert` (`0x1072f370`, called at `0x107e87a2`–`0x107e87d8`). It checks only that `!@#$` occurs anywhere (`InStr`), then takes the string **from index 5 to the end** (`Mid(5)`, `0x1072f3e4`–`0x1072f3f0`) and replaces that key with the `m_GiftMessage` text from `ZNetwork.twt`. So the marker must be at the very start: send `!@#$_<Key>`. DLL; tested in-game for the level-up gift title only (body text, other TypeCodes and other keys not tested).
- Failure popups take a key too (section 1.4).
