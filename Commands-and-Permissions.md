# Commands and Permissions

HandyPhone has one command, `/handyphone`. Its subcommands are **moderation tools** for server staff; players have no commands
(everything else happens inside the phone). The first four act on a player's phone; `post` and `reports` act on **scroll.in**, the public photo feed (new in 1.4);
`clip remove` (new in 1.6) removes a video clip; `avatar` (new in 1.5) removes profile photos; `number` (new in 1.8) changes a player's phone number.

```
/handyphone mute <player> [minutes]
/handyphone unmute <player>
/handyphone info <player>
/handyphone wipe <player>
/handyphone post remove <id>
/handyphone reports
/handyphone reports dismiss <id>
/handyphone clip remove <id>
/handyphone avatar remove <player>
/handyphone avatar remove-group <id>
/handyphone number <player> <number|random>
```

## Who can use them

| Server | Rule |
|---|---|
| **Fabric, NeoForge, Forge** | Vanilla **admin level (op level 3)**, the same as `/kick` and `/ban`. The console can always use it. HandyPhone does not define a permission node on these loaders, so permission mods can't grant it separately. |
| **Paper** | Permission **`handyphone.admin`** (default: `op`). Works from a **player or the console only**: command blocks and other automatic senders are refused, so a command block can't wipe accounts. |

Granting it on Paper (example with LuckPerms): `lp user <name> permission set handyphone.admin true`.

## The `<player>` argument

- **Fabric, NeoForge, Forge:** a name or a selector (e.g. `@p`) that resolves to **exactly one** player. If the player is offline, the name the server already knows is used.
  More than one match: "Choose a single player."
- **Paper:** a name only. The player must be online, or in the server's cached profiles (it never looks names up over the network). Tab-complete suggests online players.

The player must **already have a phone account** on this server (they must have used the phone at least once). Otherwise you get
"That player has never used the phone on this server."

Every successful `mute`, `unmute`, `wipe` and `post remove` (and the removal commands below) is shown to the person who ran the command **and to the other online admins** (and to the console), so moderation leaves a trail.
`info`, `reports` and `reports dismiss` are shown only to whoever ran them. On Fabric, NeoForge and Forge this follows the vanilla `sendCommandFeedback` game rule.
The text follows the language of the admin's game (the console uses English).

## `mute`

```
/handyphone mute <player> [minutes]
```

Stops the player from **sending anything from the phone**. `minutes` goes from 1 to 2,628,000 (five years). **Leave it out for a mute with no end date**
(it lasts until you `unmute`).

What a muted player can't do:

- send messages, photos, clips, locations or saved places;
- create groups and send group invites;
- send photos or clips from the gallery (new uploads are refused);
- start live location sharing (a share already running is **stopped**);
- make calls, and their **voice is removed from calls** (the call keeps going and they still hear the others);
- post, like, comment or report on **scroll.in** (they can still look at it and delete their own posts).

They can still read and receive messages and use the Map. Photos and clips they take can't be uploaded to the server while muted. When they try to send, the phone tells them they are muted.
(This is different from *blocking*, where the blocked person is told nothing: see [Moderation and Privacy](Moderation-and-Privacy#blocking).)

Examples:

```
/handyphone mute Steve 30      # 30 minutes
/handyphone mute Steve         # no end date
```

Results: `Muted for 30 minute(s).` or `Muted with no end date (use /handyphone unmute).`

## `unmute`

```
/handyphone unmute <player>
```

Removes the mute. Result: `Mute removed.` (or `That player wasn't muted.`).

## `info`

```
/handyphone info <player>
```

A one-line summary so you can decide what to do. It never shows message content and never says *who* someone is on a call with:

```
Number 123-456 | muted: no | chats: 3 | stored messages: 12 | groups created: 1 | photos: 2 | places: 0 | blocked: 0 | on a call: no
```

`photos` counts photos **and clips** together.

`muted` is `no`, `no end date`, or `N more min`. `on a call` is `no` or `yes (state, call id)`.

## `wipe`

```
/handyphone wipe <player>
```

Use it when a player sent something that has to go (abuse, illegal images...). **The evidence is archived first; if the archive can't be written, nothing is deleted.**

**What it deletes:**

- every **message the player sent**, in every conversation (photos in those messages are released too);
- every **group the player created**, with all its messages (also other people's messages in it);
- every **photo in the player's gallery** and every **video clip** (new in 1.6);
- the player's **profile photos** (the one for the phone number and the one for scroll.in) and the photos of the **groups they created** (new in 1.5);
- every **saved place**;
- the player's **call history**;
- on **scroll.in**: every post by the player (their photos are deleted, so their posts go too), their likes and comments on other posts, their reports, and their scroll.in name;
- and it **stops** their live location sharing, cancels a photo upload in progress, and ends any call they are in.

**What it does NOT delete:** the account and phone number, contacts, the block list, a mute, and messages other people sent to them in direct chats.
Online players see the changes right away.

**Where the archive goes:** `<world>/handyphone/moderacao/<yyyyMMdd-HHmmss>-<n>-<player uuid>/` (folder names are Portuguese; the name `moderacao` means "moderation"):

| File | Contains |
|---|---|
| `wipe.json` | player UUID, phone number, time, **every message deleted** (conversation, sequence, time, text, photo id, location), **saved places**, a list of photos (`fotos`) and clips (`clipes`), and under `scrollIn` their scroll.in posts (id, photo, caption, time) and comments |
| `grupo-<id>.json` | one file per deleted group, with its whole content |
| `fotos/` | a copy of the player's photos (full size and thumbnails) |
| `clipes/` | a copy of the player's clips (the clip file and its thumbnail) |
| `fotos-de-perfil/` | a copy of the profile photos that were removed (the player's and those of the groups deleted) |

Archives are **never deleted automatically**. They are readable files: protect them, and delete them yourself when you no longer need them.
The result line shows the counts and the folder: `Deleted: N message(s), N group(s), N photo(s) and N place(s). Evidence kept in <folder>`.

`photosEnabled=false` does not remove existing photos. Use `wipe` to take content away.

> Groups deleted because everyone left (only one member remains) are also archived, in `<world>/handyphone/moderacao/grupos-apagados/<id>.json`, if they had messages.

## `post remove`

```
/handyphone post remove <id>
```

Takes a post off **scroll.in** for everyone (a post with a clip too). The post id is shown to admins in the phone (the "⋮" menu of any post says `Post ID: N`) and in `/handyphone reports`.
**The evidence is archived first; if the archive can't be written, nothing is removed.**

The archive goes to `<world>/handyphone/moderacao/<yyyyMMdd-HHmmss>-scrollin-<id>/`:

| File | Contains |
|---|---|
| `publicacao.json` ("post") | post id, author UUID and name, photo id, caption, time, number of likes, **every comment** (author, name, text, time) and the **reports** (who, when) |
| the photo files | a copy of the posted photo, or of the posted clip (full size and thumbnail) |

The photo or clip itself **stays in the author's gallery** (and in any chat it was sent to); only the post goes. To remove a clip everywhere, use [`clip remove`](#clip-remove); to remove everything
a player posted, use `wipe`.
Result: `Post N by <name> removed. Evidence kept in <folder>`. Open reports for that post leave the queue.

## `reports`

```
/handyphone reports
```

The queue of reported scroll.in posts, grouped by post, most recently reported first (up to 15 lines):

```
Reported posts: 2
#42 by Steve: 3 report(s) · caption text…
#17 by Alex: 1 report(s) · another caption
```

When a player reports a post, admins who are online with the mod get a notice on their phone ("New report: /handyphone reports").
After you look at a post, either remove it (`post remove`) or keep it (`reports dismiss`).

## `reports dismiss`

```
/handyphone reports dismiss <id>
```

Keeps the post and takes its reports out of the queue. The players who reported it **still don't see it** in their own feed.
Result: `N report(s) on post <id> dismissed.` (or `Post <id> not found.` if it has no open reports).

## `clip remove`

```
/handyphone clip remove <id>
```

New in 1.6. Removes one **video clip** from everywhere: the owner's gallery, every conversation it was sent to and scroll.in. Use it when you know the clip's id (clips and photos share one
counter, so the id is the same number you see for the clip in the archives: the `clipes` list in `wipe.json`, or the photo id in a scroll.in `publicacao.json`).
**The evidence is archived first; if the archive can't be written, nothing is removed.**

The archive goes to `<world>/handyphone/moderacao/<yyyyMMdd-HHmmss>-clip-<id>/`: `clipe.json` (clip id, owner UUID and phone number, time, size, length in milliseconds, whether it came
from the computer, whether the owner had deleted it, and the conversations it was in) plus a copy of the clip file and its thumbnail.
Result: `Clip N by <number> removed. Evidence kept in <folder>` (or `Clip N not found.`). Posts on scroll.in that held that clip are removed with it.
`wipe` also covers all of a player's clips, and `mute` stops new ones.

## `avatar remove`

```
/handyphone avatar remove <player>
/handyphone avatar remove-group <id>
```

New in 1.5. Takes down **profile photos**. `avatar remove <player>` removes both of the player's photos (the one tied to their phone number and the one on their scroll.in profile);
`avatar remove-group <id>` removes a group's photo, where `<id>` is the group's **conversation id** (the number in `conversations/<id>.json`, and in a `grupo-<id>.json` archive).
The photo a player *chose* stays in their gallery: only the profile photo goes. Nothing stops them from setting another one: use `mute` for that.
**The evidence is archived first; if the archive can't be written, nothing is removed.** It goes to `moderacao/<yyyyMMdd-HHmmss>-fotos-de-perfil-<player uuid>/` or
`moderacao/<yyyyMMdd-HHmmss>-foto-do-grupo-<id>/`. Results: `Profile photos removed. Evidence kept in <folder>`, `Group photo removed.`, or `This account has no profile photo.`

## `number`

```
/handyphone number <player> <number|random>
```

New in 1.8. Changes a player's **phone number**. The new number has **3 to 9 digits** and can't start with 0; `random` draws one the same way as for a new account.
Chats, groups, contacts and call history move to the new number. The **old number is retired for good**: it's saved in `accounts.json` and never handed out again, so nobody can take over someone's old number.
Players who are online get the change right away.
Results: `Number changed: <old> → <new>. The old number is retired.`, `That player already has the number <n>.`, `The number <n> is taken or retired.` or
`The number must have 3 to 9 digits and can't start with 0.`

## Server log

A wipe, a `post remove`, a `clip remove` or an `avatar remove` logs a line with the prefix `HandyPhone:` (counts or id, and archive folder). A cancelled one logs an `error`. New posts and reports are logged too.

## Errors you may see

| Message | Meaning |
|---|---|
| `The phone isn't active on this server.` | The phone service isn't running (server still starting or stopped). |
| `The phone data is locked (unreadable file); check the server log.` | `accounts.json` was unreadable and there is no usable backup. Nothing is written until you fix it. See [Moderation and Privacy](Moderation-and-Privacy#where-the-data-lives). |
| `That player has never used the phone on this server.` | No account for that UUID. |
| `Choose a single player.` | The argument matched none or several players. |
| `Couldn't archive the evidence in <folder>; nothing was deleted.` | The wipe, `post remove`, `clip remove` or `avatar remove` was cancelled safely: check disk space and permissions. |
| `Post <id> not found.` | No post with that id (already removed), or, for `reports dismiss`, no open reports on it. |
| `Clip <id> not found.` | No clip with that id (already removed, or the number is a photo). |
| `This account has no profile photo.` | Nothing to remove for that player or group id. |
