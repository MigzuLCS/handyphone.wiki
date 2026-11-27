# Configuration

Two kinds of settings exist: the **server owner's file** (this page, first part) and the **player's own settings** inside the phone (second part).

## Server owner: `handyphone-server.json`

| Server | Location |
|---|---|
| Fabric | `config/handyphone-server.json` |
| Paper | `plugins/HandyPhone/handyphone-server.json` (the Fabric `config/` folder is ignored: copy the file) |

How the file behaves:

- **Created on first start** with the defaults, so you have something to edit.
- **Read only at startup.** There is no reload command: edit, then restart.
- **Rewritten on every start.** New options from newer versions are added with their defaults; numbers outside their range are **clamped** (ranges below).
  The `_leia_me` field is overwritten with the current notes (don't write in it).
- **A broken file fails closed.** If the JSON can't be read (a stray comma, a wrong type), HandyPhone logs an `error`, **does not touch the file**, and
  turns these OFF until you fix it and restart: `liveLocationEnabled`, `mapTilesEnabled`, `locationMessagesEnabled`, `allowComputerUpload`,
  `photosEnabled`, `callsEnabled` and `publicFeed` (scroll.in). Other options stay at their defaults.

### Photos

| Key | Default | Range | What it does |
|---|---|---|---|
| `photosEnabled` | `true` | on/off | Master switch for photos. Off: new photos are refused (camera, gallery upload, sending a photo in a chat). Photos **already in conversations can still be downloaded** by the people in them; to remove content use [`/handyphone wipe`](Commands-and-Permissions#wipe). |
| `allowComputerUpload` | `true` | on/off | Accept images dragged or pasted (Ctrl+V) from the player's computer. Off: the server refuses them and the app hides the option. **This is a convenience, not protection:** the server can't tell a camera photo from an image by its bytes, so a modified client can still upload. What limits the damage is validation, size, quota and rate limits, which always apply. |
| `photoQuotaMb` | `30` | 1 to 4096 | Photo storage per player, in MB. |
| `maxPhotosPerPlayer` | `500` | 1 to 500 | Maximum photos per player (500 is the hard cap). |
| `photoTotalMb` | `2048` | at least `photoQuotaMb`, up to 1,000,000 | Cap for **all** photos on the server together, in MB, so many accounts times the quota can't fill the disk. |

Photos are always re-encoded by the server: JPEG, at most 640 px on the long side and 200 KB each. Photos a player deleted but that are still in
someone's chat have a cap of their own, the same size as the player's quota (see [Moderation and Privacy](Moderation-and-Privacy#limits-in-plain-words)).
The server also refuses new photos when less than 256 MB of disk is free.

### Map and location

| Key | Default | Range | What it does |
|---|---|---|---|
| `locationMessagesEnabled` | `true` | on/off | Sending your location (current or a pinned spot) in a message. Off: refused, options hidden. |
| `liveLocationEnabled` | `true` | on/off | Sharing live location (15 min, 1 h or 8 h). Off: refused, option hidden. |
| `mapTilesEnabled` | `true` | on/off | Deliver squaremap tiles to the Map app. Squaremap shows everything explored, including hidden bases: turn this off, or use `mapRadiusBlocks`, if that is a problem. |
| `mapRadiusBlocks` | `0` | 0 to 30,000,000 | Only deliver tiles that touch a square of this radius (in blocks) around the player's **current** position. `0` = no limit. **The real minimum is about 512 blocks** (the smallest tile): a value like 64 does *not* show "only 64 blocks"; the whole 512x512 region touching the square is delivered. |
| `maxSavedPlaces` | `32` | 1 to 100 | Saved places per player. |

Live location sharing is **never written to disk**: a restart, leaving the game, expiry or stopping it ends it.

### Calls

Calls need **Simple Voice Chat** on the server and on the players. See [Server Setup](Server-Setup#simple-voice-chat-calls).

| Key | Default | Range | What it does |
|---|---|---|---|
| `callsEnabled` | `true` | on/off | Voice calls. Off: the server refuses calls, the Phone app says they are unavailable, and calls in progress end. |
| `crossDimensionCalls` | `true` | on/off | Voices carry across dimensions. Off: people only hear each other in the same dimension. |
| `maxCallParticipants` | `8` | 2 to 32 | People at once in a **group** call. Two-person calls are not affected. |
| `ringSeconds` | `30` | 5 to 120 | How long a call rings before it becomes "not answered". |

### scroll.in

scroll.in is the public photo feed (new in 1.4). See [Features](Features#scrollin) for what players see and
[Moderation and Privacy](Moderation-and-Privacy#scrollin-reports-and-removal) for reports and removal.

| Key | Default | Range | What it does |
|---|---|---|---|
| `publicFeed` | `true` | on/off | Master switch for scroll.in. Off: the server refuses everything about the feed and the icon disappears from the phones. Posts already saved are kept on disk (not shown) and come back if you turn it on again. |
| `feedPhotoSource` | `"camera"` | `"camera"` or `"any"` | Which photos can be posted. `camera` = only photos taken with the phone's Camera (the server stamped where they were taken and they weren't declared as coming from the computer). `any` = also pictures uploaded from the computer. Any other value becomes `camera`. **Like `allowComputerUpload`, this is a convenience, not protection:** a modified client can claim a picture came from the camera. |
| `feedPostsPerDay` | `10` | 1 to 200 | Posts per player in any 24 hours. |
| `feedMaxPosts` | `2000` | 10 to 10,000 | Posts on the whole server. Past this, the **oldest** posts leave the feed (the photo stays in its owner's gallery). |

Posts **reference** the photo in the owner's gallery (no copy), so they count toward that player's photo quota, and deleting the photo removes the post.
A post never carries where the photo was taken. Fixed limits (not configurable): caption 256 characters, comment 150; comments **6 per minute and 60 per hour** per player;
a post keeps its latest **200** comments, with at most **20 by the same player**; **50,000** comments on the whole server; **10 reports per hour** per player.

### The `_leia_me` field

`_leia_me` ("read me") is a note HandyPhone writes into the file on every start (JSON has no comments). It repeats the warnings from this wiki:
`allowComputerUpload` is not protection, the effective minimum of `mapRadiusBlocks` is about 512, `photosEnabled=false` does not hide existing photos, the owner can read everything,
what a broken file turns off, how calls and `mute` interact, and that "busy" / "declined" tell the caller the number is online.

### Example

```json
{
  "allowComputerUpload": false,
  "photosEnabled": true,
  "photoQuotaMb": 20,
  "maxPhotosPerPlayer": 200,
  "photoTotalMb": 1024,
  "locationMessagesEnabled": true,
  "liveLocationEnabled": true,
  "mapTilesEnabled": true,
  "mapRadiusBlocks": 1024,
  "maxSavedPlaces": 32,
  "callsEnabled": true,
  "crossDimensionCalls": false,
  "maxCallParticipants": 6,
  "ringSeconds": 30,
  "publicFeed": true,
  "feedPhotoSource": "camera",
  "feedPostsPerDay": 5,
  "feedMaxPosts": 2000
}
```

### Limits that are *not* in the file

Anti-spam limits (messages per few seconds, groups per hour, packet budget, call attempts...) are fixed in the code on purpose. They are listed in
[Moderation and Privacy](Moderation-and-Privacy#limits-in-plain-words).

## Player: Settings app (inside the phone)

Players change these in the phone's **Settings** app (they are saved per player, on the player's computer, in `config/handyphone.json`).
They never affect other players, except **Show to others**.

| Section | Option | Default | Notes |
|---|---|---|---|
| **Appearance** | Interface style | **Minimalist** | Classic (2009), Aero (2012), Minimalist (2016), Modern. |
| | Accent color | Automatic | Automatic = the style's own color; or pick a color. |
| **Navigation** | Scroll speed | 100% | 50% to 200%. |
| | Sway while walking | 10% | 0% to 100%. How much of the walking bob the phone in hand keeps (low = steadier). |
| | Controls hint | On | The short hint shown when you take the phone out. |
| **Highlight & cursor** | Wheel highlight | Fluid | Fluid, Calm or Simple (a still border). |
| | Highlight color | Automatic | A different shade of the accent color, or your own. |
| | Cursor | Cross | Cross or Hand; only with the phone expanded. |
| **Sounds** | Interface sounds | On | Taps, alerts, navigation. |
| | Keyboard sound | On | Clicks while typing. |
| | Volume | 100% | 0% to 100%, all phone sounds. |
| | Phone sounds | Automatic | Which style the sounds come from (looks and sounds can be mixed, e.g. Aero looks with Minimalist sounds). |
| **Notifications** | Banner at the top | On | Messages, missed calls and live location. Errors and server notices always show. |
| | Notification sound | On | Plays when a message arrives. |
| **Privacy** | Show to others | On | Other players near you see the phone in your hand (a still image of your style, **never your screen**). Off: nobody sees it; you still see it in third person. |
| | Copy on this computer | On | Keeps a copy of the photos you take on your computer. Button to open the folder. |
| **Shortcut key** | Change key | **Z** | Press a key or a mouse button (not left/right click). Shows conflicts with other mods. "Back to default" restores Z. |

Also remembered by the phone: the Camera's grid and self-timer (off / 3 s / 10 s).

File-only options (`config/handyphone.json` on the player's computer): `localPhotosMb` (cap of the local photo copies, default 500 MB, range 50 to 20,000).

The default key is also changeable in the game's **Controls** screen (category "Migzu's HandyPhone", action "Use phone"). If another mod uses the same key,
the phone warns once in chat.
