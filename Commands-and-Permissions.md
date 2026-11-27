# Commands and Permissions

HandyPhone has one command, `/handyphone`, with four subcommands. They are **moderation tools** for server staff; players have no commands
(everything else happens inside the phone).

```
/handyphone mute <player> [minutes]
/handyphone unmute <player>
/handyphone info <player>
/handyphone wipe <player>
```

## Who can use them

| Server | Rule |
|---|---|
| **Fabric** | Vanilla **admin level (op level 3)**, the same as `/kick` and `/ban`. The console can always use it. HandyPhone does not define a permission node on Fabric, so permission mods can't grant it separately. |
| **Paper** | Permission **`handyphone.admin`** (default: `op`). Works from a **player or the console only**: command blocks and other automatic senders are refused, so a command block can't wipe accounts. |

Granting it on Paper (example with LuckPerms): `lp user <name> permission set handyphone.admin true`.

## The `<player>` argument

- **Fabric:** a name or a selector (e.g. `@p`) that resolves to **exactly one** player. If the player is offline, the name the server already knows is used.
  More than one match: "Choose a single player."
- **Paper:** a name only. The player must be online, or in the server's cached profiles (it never looks names up over the network). Tab-complete suggests online players.

The player must **already have a phone account** on this server (they must have used the phone at least once). Otherwise you get
"That player has never used the phone on this server."

Every successful result is shown to the person who ran the command **and to the other online admins** (and to the console), so moderation leaves a trail. On Fabric this follows the vanilla `sendCommandFeedback` game rule.
The text follows the language of the admin's game (the console uses English).

## `mute`

```
/handyphone mute <player> [minutes]
```

Stops the player from **sending anything from the phone**. `minutes` goes from 1 to 2,628,000 (five years). **Leave it out for a mute with no end date**
(it lasts until you `unmute`).

What a muted player can't do:

- send messages, photos, locations or saved places;
- create groups;
- send photos from the gallery (new uploads are refused);
- start live location sharing (a share already running is **stopped**);
- make calls, and their **voice is removed from calls** (the call keeps going and they still hear the others).

They can still read and receive messages and use the Map. Photos they take can't be uploaded to the server while muted. When they try to send, the phone tells them they are muted.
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

`muted` is `no`, `no end date`, or `N more min`. `on a call` is `no` or `yes (state, call id)`.

## `wipe`

```
/handyphone wipe <player>
```

Use it when a player sent something that has to go (abuse, illegal images...). **The evidence is archived first; if the archive can't be written, nothing is deleted.**

**What it deletes:**

- every **message the player sent**, in every conversation (photos in those messages are released too);
- every **group the player created**, with all its messages (also other people's messages in it);
- every **photo in the player's gallery**;
- every **saved place**;
- the player's **call history**;
- and it **stops** their live location sharing, cancels a photo upload in progress, and ends any call they are in.

**What it does NOT delete:** the account and phone number, contacts, the block list, a mute, and messages other people sent to them in direct chats.
Online players see the changes right away.

**Where the archive goes:** `<world>/handyphone/moderacao/<yyyyMMdd-HHmmss>-<n>-<player uuid>/` (folder names are Portuguese; the name `moderacao` means "moderation"):

| File | Contains |
|---|---|
| `wipe.json` | player UUID, phone number, time, **every message deleted** (conversation, sequence, time, text, photo id, location), **saved places**, and a list of photos |
| `grupo-<id>.json` | one file per deleted group, with its whole content |
| `fotos/` | a copy of the player's photos (full size and thumbnails) |

Archives are **never deleted automatically**. They are readable files: protect them, and delete them yourself when you no longer need them.
The result line shows the counts and the folder: `Deleted: N message(s), N group(s), N photo(s) and N place(s). Evidence kept in <folder>`.

`photosEnabled=false` does not remove existing photos. Use `wipe` to take content away.

> Groups deleted because everyone left (only one member remains) are also archived, in `<world>/handyphone/moderacao/grupos-apagados/<id>.json`, if they had messages.

## Server log

A wipe logs a line with the prefix `HandyPhone:` (counts and archive folder). A cancelled wipe logs an `error`.

## Errors you may see

| Message | Meaning |
|---|---|
| `The phone isn't active on this server.` | The phone service isn't running (server still starting or stopped). |
| `The phone data is locked (unreadable file); check the server log.` | `accounts.json` was unreadable and there is no usable backup. Nothing is written until you fix it. See [Moderation and Privacy](Moderation-and-Privacy#where-the-data-lives). |
| `That player has never used the phone on this server.` | No account for that UUID. |
| `Choose a single player.` | The argument matched none or several players. |
| `Couldn't archive the evidence in <folder>; nothing was deleted.` | The wipe was cancelled safely: check disk space and permissions. |
