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
| [`/handyphone reports`](Commands-and-Permissions#reports) and [`post remove`](Commands-and-Permissions#post-remove) | Handle reported scroll.in posts; remove one post **after archiving evidence**. |
| [`/handyphone clip remove`](Commands-and-Permissions#clip-remove) | Remove one video clip from everywhere, **after archiving evidence** (1.6). |
| [`/handyphone avatar remove`](Commands-and-Permissions#avatar-remove) | Take down a player's or a group's profile photo, **after archiving evidence** (1.5). |
| [Config switches](Configuration) | Turn photos, clips, computer uploads, live location, map tiles, calls and scroll.in off, or limit them. |
| Players' own **Block** | Players protect themselves (below). |

## Blocking

Each player can block phone numbers (menu "⋮" in a conversation, or Contacts > Blocked). The design goal is that **the blocked person never finds out**:

- Messages from a blocked number are still "sent" for the sender, but the blocker never sees them (not in history, the list, unread counts or notices).
  Unblocking later does not reveal what was hidden. In a group, everyone else sees them normally.
- This covers text, photos, clips, locations and group invitations. A group created by someone you blocked doesn't show up until a member you didn't block speaks.
- **Live location:** blocking works in both directions, when the other person looks.
- **Calls:** if the person you blocked calls you, it rings **falsely** on their side ("Calling...") and ends as "not answered", exactly like an unanswered call. You receive nothing and don't
  show as busy. A blocked person is never shown "blocked".
- A player can block up to **100** numbers.
- Blocking doesn't hide anything from *you*, the owner: it is a social tool, not a deletion.

A player blocking someone in a group call doesn't end the call; it only separates the two of them.

**scroll.in:** blocking works in both directions: the two players don't see each other's posts, comments or like/comment notices, and the profile of
someone who blocked you looks empty. Nothing tells either of them.

**Mute is different** (it's yours, not theirs): a muted player *is* told they are muted.

## Groups, invites and profile photos (1.5)

- **Invites, not adds.** Creating a group sends invites; nobody joins without accepting, and someone who joins only sees messages and photos from that moment on.
- **Declining looks like silence.** If someone declines, the person who invited is not told: the invite stays pending (only the group owner sees pending invites) until it expires after 7 days.
  An invite to someone who blocked you, or who recently declined, looks exactly the same to you as a normal one that just isn't answered, so invites can't be used to find out who blocked whom.
- **Owner.** A group has an owner, who renames it, invites more people and sets the group photo. When the owner leaves, the longest-standing member takes over.
  A group left with one person and no pending invites is archived (in `moderacao/grupos-apagados/`) and removed.
- **Limits:** 30 invites per hour per player, 5 per day to the same person, 20 pending invites per person, 6 renames per hour, groups up to 16 members.
- **Profile photos** are decided by the server: the photo tied to a phone number is seen only by people the owner saved as a contact, people the owner has answered in a chat and
  people in a group with them; a block in either direction shows "no photo" and the answer is identical to "has no photo". The scroll.in photo is separate and never linked to the
  number. A group photo is seen only by members. Changing a photo is limited to 10 times per hour. The server crops the photo and stores a 160 px copy in `avatars/`.
  With `avatarAllowComputerPhotos=false` only Camera photos are accepted (a convenience, not protection).
- **Your tools:** [`/handyphone avatar remove`](Commands-and-Permissions#avatar-remove). `wipe` archives and removes a player's profile photos and the photos of groups they created, and withdraws their pending invites.

## Video clips

New in 1.6. Players record short clips with the Camera (up to 15 seconds, at most 4 MB), keep them in their Gallery, send them in chats and post them on scroll.in.

- **What a clip contains:** the picture, the game's sound and, **with Simple Voice Chat, voices**: the player's own microphone and the voices of the players nearby, as they would hear them.
  **The audio relayed by a HandyPhone call is never recorded**, but someone nearby who is talking on a call is heard like any other nearby voice, because the clip records what the
  recording player's game would play. `clipVoiceRecording=false` tells phones to leave voices out, but it is a **convenience, not protection**: a modified client can ignore it. Tell your
  players that voices can end up in a clip, and that the clip then belongs to the server like any other file: you can read it, and so can anyone it is shared with.
- **Checked by the server.** Every clip is validated and **each frame is decoded** before it is stored; a clip that doesn't pass is refused. Dragged-in GIFs (`allowComputerGifs`) are
  silent clips, and are also a convenience switch, not protection.
- **Where:** `<world>/handyphone/clips/`, with a quota of their own (`clipQuotaMb` per player, `clipTotalMb` for the server, `maxClipsPerPlayer`). A clip a player deleted but that is still in
  a chat is hidden and kept for the people who received it, with its own cap, like photos.
- **Limits that always apply:** 4 clip uploads per minute per player, a 30-second wait after a clip is refused, 120 seconds to finish an upload, and a 64 MB cap on clips uploading at the same moment
  server-wide. Clip uploads run on their own thread, so they don't hold up photos.
- **Your tools:** [`/handyphone clip remove <id>`](Commands-and-Permissions#clip-remove) removes one clip everywhere (archived first); `wipe` removes all of a player's clips; `mute` stops new ones;
  [`post remove`](Commands-and-Permissions#post-remove) removes a scroll.in post that holds a clip (the clip file is copied into the evidence).
- **Older phones:** players on 1.5 or older see a clip in a chat or in scroll.in as its thumbnail picture, never as video.

## scroll.in: reports and removal

scroll.in (new in 1.4) is **public**: everything posted there is seen by everyone on the server. What protects players:

- **Names, not numbers.** A post shows the author's Minecraft name (the last one the server saw), never their phone number. Behind it the server uses a random id per account.
- **No location.** A post never carries where the photo was taken (even though the server knows it for camera photos).
- **Any photo by default since 1.5** (`feedPhotoSource` = `any`); set `camera` to accept only photos taken with the Camera (a config file from 1.4 keeps `camera`). Like `allowComputerUpload`, this is a convenience: a modified client can still claim a picture came from the camera. Since 1.6, posts can hold clips under the same rule.
- **Reports.** Every post has a "⋮" menu with **Report**. The reported post disappears from the reporter's feed at once and goes into a queue in `feed.json`.
  Admins online with the mod get a notice ("New report: /handyphone reports"), and see each post's id in its "⋮" menu.
- **Your tools:** [`/handyphone reports`](Commands-and-Permissions#reports) lists the queue; [`post remove <id>`](Commands-and-Permissions#post-remove) archives the post
  (with its photo, comments and reports) in `moderacao/<date>-scrollin-<id>/` and removes it; [`reports dismiss <id>`](Commands-and-Permissions#reports-dismiss) keeps it
  (the reporters still don't see it).
- **`mute`** stops a player from posting, liking, commenting and reporting. **`wipe`** removes their posts, likes, comments and reports (archived in `wipe.json` under `scrollIn`).
- Players also see **Activity** (likes and comments on their posts) in the app, and a pink dot next to the hotbar. A like or comment notice only reaches the author while they are online: the server doesn't store them.
- The author can delete their own post (the photo stays in their gallery) and any comment on it; everyone can delete their own comments. Deleting the photo from the gallery removes the post.

Limits: posts per day per player (`feedPostsPerDay`, default 10) and on the whole server (`feedMaxPosts`, default 2000; the oldest leave first); comments 6 per minute
and 60 per hour per player, 20 per player on one post, 200 per post (the oldest go), 50,000 on the server; captions 256 characters, comments 150; **10 reports per hour** per player.

Known limits: the admin status (post ids in the menu, report notices) is read when the admin joins, so a new op sees it after rejoining; the per-day and per-hour counters
live in memory and start over when the server restarts.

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
- Clips have their own limits, listed under [Video clips](#video-clips) above.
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
| `feed.json` | scroll.in: posts (photo id, caption, time), likes, comments, the report queue, and each author's random id and last name. Posts point to the photo in `photos/`, no copy. |
| `photos/` | The image files (full size and thumbnail), plus `<player uuid>.json` per player with each photo's metadata (time, size, whether it came from the computer, whether it was hidden, and where camera photos were taken). |
| `clips/` | Video clips (1.6): the clip files and their thumbnails, with a metadata file per player like `photos/`. |
| `avatars/` and `avatars.json` | Profile photos (1.5): 160 px JPEG copies, and the index of who has one. If the index is unreadable, profile photos stay off and the file is not touched. |
| `moderacao/` | Wipe archives, removed scroll.in posts and clips, removed profile photos and deleted groups (see below). Folder names are Portuguese; `moderacao` = "moderation". |

**Back them up with the world.** Saving happens in the background, off the main server thread, with atomic file swaps (a crash leaves the old file, not half a file).

**Not stored on disk:** live location sharing (a restart ends it), and **call audio** (the server only relays it; HandyPhone records nothing; a different plugin could).

**If a file is damaged (it fails closed, on purpose):**

- Unreadable `accounts.json`: it is copied to `accounts.json.corrompido-<date>` and the `.bak` is used. If there is no usable backup, the phone **locks**: nothing is written, no account is created, requests are refused, and the log shows an `error` until you fix it.
- Unreadable conversation file: renamed `.corrompido-<date>` (kept, never overwritten) and loading continues with the rest. Accounts, photos and conversations are loaded one by one, so one bad file doesn't stop the others.
- Unreadable `feed.json`: a copy is kept as `feed.json.corrompido-<date>`, scroll.in stays **off**, and the file is never overwritten until you fix it.
- Unreadable `handyphone-server.json`: sensitive features are turned **off** until you fix it (see [Configuration](Configuration)).

## What the owner can read on disk

| You can read | Where |
|---|---|
| All messages (text, sender, time), including in groups | `conversations/*.json` |
| Photos players took or imported | `photos/` |
| Video clips, with the sound and the **voices** they recorded | `clips/` |
| Profile photos | `avatars/` |
| Locations sent in messages (dimension and coordinates) | `conversations/*.json` |
| Saved places, contacts, block lists, call history (who called whom, when, for how long) | `accounts.json` |
| Where each camera photo was taken (dimension and coordinates; recorded by the server) | `photos/<uuid>.json` |
| Messages and photos hidden by a block (the blocker doesn't see them, you do) | the same files |
| scroll.in posts, comments, likes and who reported what | `feed.json` |

Other players can't see these. Players **can** see, of each other: the phone number (that you tell them), a still image of the phone in the hand (unless they turn it off), the location someone *chooses* to share, and what someone posts on scroll.in (photo, caption, name, likes and comments).

**Data that outlives deletion** (so you aren't surprised): photos and clips hidden by their owner but still in a chat; `moderacao/grupos-apagados/`; and **wipe, `post remove`, `clip remove` and `avatar remove` archives**, which are never deleted automatically.

## A moderation routine that works

1. `/handyphone info <player>`: look at the counts without opening anything.
2. `/handyphone mute <player> 60`: stop it while you investigate.
3. Read the evidence in `conversations/` and `photos/` if you need to.
4. `/handyphone wipe <player>` if content must go (it archives first), then `unmute` or keep them muted.
5. Delete old archives when you no longer need them.

Ideas not built yet (so don't look for them): reports for messages (reports exist only on scroll.in), "only contacts can message me". Group invitations that must be accepted and inviting more people (by the group owner) exist since 1.5.
