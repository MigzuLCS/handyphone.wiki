# Moderation and Privacy

HandyPhone treats the **server as the authority**: numbers, messages, photos and places live on the server, and nothing the client sends is trusted.
This page explains what protects your players, what you (the owner) can do, and, honestly, what you can read.

## The short version

> **The server owner can read everything players send through the phone**: messages, photos, places and locations. It is stored as plain,
> unencrypted JSON and JPEG files in `<world>/handyphone/`. Tell your players, and don't share anything on a server whose owner you don't trust.

Also: on an **offline-mode** server (`online-mode=false`) anyone can join with another person's UUID, and so read that person's phone.

## Your tools, at a glance

| Tool | Use it for |
|---|---|
| [`/handyphone mute`](Commands-and-Permissions#mute) | Stop someone from sending anything (temporary or until you undo it). |
| [`/handyphone info`](Commands-and-Permissions#info) | See an account's size at a glance, without reading its content. |
| [`/handyphone wipe`](Commands-and-Permissions#wipe) | Remove what someone sent, **after archiving evidence**. |
| [Config switches](Configuration) | Turn photos, computer uploads, live location, map tiles and calls off, or limit them. |
| Players' own **Block** | Players protect themselves (below). |

## Blocking

Each player can block phone numbers (menu "⋮" in a conversation, or Contacts > Blocked). The design goal is that **the blocked person never finds out**:

- Messages from a blocked number are still "sent" for the sender, but the blocker never sees them (not in history, the list, unread counts or notices).
  Unblocking later does not reveal what was hidden. In a group, everyone else sees them normally.
- This covers text, photos, locations and group invitations. A group created by someone you blocked doesn't show up until a member you didn't block speaks.
- **Live location:** blocking works in both directions, when the other person looks.
- **Calls:** if the person you blocked calls you, it rings **falsely** on their side ("Calling...") and ends as "not answered", exactly like an unanswered call. You receive nothing and don't
  show as busy. A blocked person is never shown "blocked".
- A player can block up to **100** numbers.
- Blocking doesn't hide anything from *you*, the owner: it is a social tool, not a deletion.

A player blocking someone in a group call doesn't end the call; it only separates the two of them.

**Mute is different** (it's yours, not theirs): a muted player *is* told they are muted.

## Limits in plain words

These limits are built in (not configurable) to keep one player from flooding the server or other players. A normal player never notices them.
Hitting one shows a "Slow down!" notice on the phone.

**Messages and chats**
- At most **8 messages every 5 seconds** per player (photos count like text). Text is up to 256 characters.
- A conversation keeps its latest **300** messages (the oldest go first; messages hidden by a block go first so a blocked person can't push out real history).
- A player lists at most **200 conversations** they opened or wrote in; contacts up to **100**; blocked numbers up to **100**; groups up to **16** members.
- Creating groups: **3 per minute and 20 per hour**. Names the phone uses for its own system messages (in every language) can't be used as group or place names.
- Looking up **new** phone numbers (to message, add a contact, block or add to a group): **20 new numbers per hour**, so nobody can scan every number.
  Numbers you already know don't count.

**Packets (anything the phone asks the server)**
- Each player has a budget of **60 "tokens" that refill at 12 per second**; every action costs some (sending a message 1, creating a group 10, ...). Out of
  tokens, the request is **dropped** with a notice. Only a modified client keeps going: after roughly 300 dropped packets in a short time, the player is **disconnected**.
- The budget protects the cost of the *reply*. It doesn't stop raw connection floods: use `rate-limit` in `server.properties` for that.

**Photos**
- Re-encoded by the server to JPEG, max **640 px** and **200 KB**; the server checks the image by decoding it.
- **20 upload attempts per minute**, one upload at a time. New photos are refused when less than 256 MB of disk is free.
- Per-player quota (`photoQuotaMb`), photo count cap (`maxPhotosPerPlayer`) and a server-wide cap (`photoTotalMb`).
- A deleted photo that is still in a chat is hidden and kept for the people who received it, and has its **own cap equal to the quota**, so "send, delete, repeat"
  can't fill your disk. A hidden photo can't be sent again. When no chat uses it any more, the file disappears.
- Photo downloads are rate-limited per player (a burst of about 3 MB, then about 512 KB/s).

**Map and location**
- Map tiles: a small number of requests in flight and about 384 KB/s per player.
- Starting live location shares: **6 every 10 minutes** per player. Saved-place actions: **12 every 10 seconds**.

**Calls** (when enabled)
- **10 call attempts per minute and 60 per hour**, counted even if they fail.
- **5 unanswered rings in 5 minutes** from the same caller to the same number (or group). Answering gives the ring back.
- Number scanning counts against the same **20 new numbers per hour** as messages.
- Group calls hold up to `maxCallParticipants` (default 8).

> **Privacy detail for calls:** "busy" and "declined" are shown only to callers who were **not** blocked, and they tell the caller that the number is online or in a call.
> Everything else (blocked, offline, no mod) looks the same: it rings and ends as "not answered".

## Where the data lives

Everything is in the world folder, in `<world>/handyphone/` (on a dedicated server, `world/handyphone/` unless you changed `level-name`). It is the same on Fabric and Paper.

| Path | Contents |
|---|---|
| `accounts.json` | Phone numbers, contacts, read marks, saved places, block lists, mutes, call history. |
| `accounts.json.bak` | Backup copy, refreshed on each save. |
| `conversations/<id>.json` | One file per conversation: members and messages. |
| `photos/` | The image files (full size and thumbnail), plus `<player uuid>.json` per player with each photo's metadata (time, size, whether it came from the computer, whether it was hidden, and where camera photos were taken). |
| `moderacao/` | Wipe archives and deleted groups (see below). Folder names are Portuguese; `moderacao` = "moderation". |

**Back them up with the world.** Saving happens in the background, off the main server thread, with atomic file swaps (a crash leaves the old file, not half a file).

**Not stored on disk:** live location sharing (a restart ends it), and **call audio** (the server only relays it; HandyPhone records nothing; a different plugin could).

**If a file is damaged (it fails closed, on purpose):**

- Unreadable `accounts.json`: it is copied to `accounts.json.corrompido-<date>` and the `.bak` is used. If there is no usable backup, the phone **locks**: nothing is written, no account is created, requests are refused, and the log shows an `error` until you fix it.
- Unreadable conversation file: renamed `.corrompido-<date>` (kept, never overwritten) and loading continues with the rest. Accounts, photos and conversations are loaded one by one, so one bad file doesn't stop the others.
- Unreadable `handyphone-server.json`: sensitive features are turned **off** until you fix it (see [Configuration](Configuration)).

## What the owner can read on disk

| You can read | Where |
|---|---|
| All messages (text, sender, time), including in groups | `conversations/*.json` |
| Photos players took or imported | `photos/` |
| Locations sent in messages (dimension and coordinates) | `conversations/*.json` |
| Saved places, contacts, block lists, call history (who called whom, when, for how long) | `accounts.json` |
| Where each camera photo was taken (dimension and coordinates; recorded by the server) | `photos/<uuid>.json` |
| Messages and photos hidden by a block (the blocker doesn't see them, you do) | the same files |

Other players can't see these. Players **can** see, of each other: the phone number (that you tell them), a still image of the phone in the hand (unless they turn it off), and the location someone *chooses* to share.

**Data that outlives deletion** (so you aren't surprised): photos hidden by their owner but still in a chat; `moderacao/grupos-apagados/`; and **wipe archives**, which are never deleted automatically.

## A moderation routine that works

1. `/handyphone info <player>`: look at the counts without opening anything.
2. `/handyphone mute <player> 60`: stop it while you investigate.
3. Read the evidence in `conversations/` and `photos/` if you need to.
4. `/handyphone wipe <player>` if content must go (it archives first), then `unmute` or keep them muted.
5. Delete old archives when you no longer need them.

Ideas not built yet (so don't look for them): reports to moderators, "only contacts can message me", group invitations that must be accepted, adding members to a group.
