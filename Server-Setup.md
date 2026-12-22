# Server Setup

HandyPhone runs on **Fabric 26.4 (also 26.4.1), 26.3, 1.21.11, 1.21.1 and 1.20.1**, **NeoForge 1.21.11 and 1.21.1** and **Forge 1.20.1**, plus the **Paper 26.4, 26.3 and 1.21.11** plugin. Players use the mod for their version and loader; the server must run the same Minecraft version. On 26.4, 26.3 and 1.21.11 you can also run a Paper server; on 1.21.1 and 1.20.1, use a Fabric, NeoForge or Forge server with the mod.

| | Fabric / NeoForge / Forge server | Paper server (26.4 / 26.3 / 1.21.11) |
|---|---|---|
| Install | HandyPhone **mod** in `mods/` (+ Fabric API on Fabric) | HandyPhone **plugin** jar in `plugins/` |
| Config file | `config/handyphone-server.json` | `plugins/HandyPhone/handyphone-server.json` |
| Data | `<world>/handyphone/` | `<world>/handyphone/` (same format) |
| Admin commands | op level 3 (the vanilla admin level) | permission `handyphone.admin` (default: op) |
| Optional add-ons | Simple Voice Chat, squaremap or BlueMap (the build for your loader) | Simple Voice Chat, squaremap or BlueMap (soft dependencies) |

The server code is the same everywhere, so features and data are identical. On 26.3 you can switch between Fabric and Paper and keep everything.

## Fabric server

1. Use **Minecraft 26.4** (or 26.4.1) or **26.3** with **Java 25**, **1.21.11** or **1.21.1** with **Java 21**, or **1.20.1** with **Java 17**, and a recent **Fabric Loader**.
2. Put **Fabric API** for that version and the HandyPhone jar for it (`handyphone-<version>-fabric-26.4.jar`, `-fabric-26.3.jar`, `-fabric-1.21.11.jar`, `-fabric-1.21.1.jar` or `-fabric-1.20.1.jar`) in `mods/`.
3. (Optional) Add **Simple Voice Chat** (for calls) and **squaremap** or **BlueMap** (for the Map app terrain). See [Optional add-ons](#optional-add-ons).
4. Start the server. On first start it creates `config/handyphone-server.json` with the defaults (see [Configuration](Configuration)) and
   `<world>/handyphone/` for the data.
5. Players install the same mod on their client (Fabric Loader + Fabric API + HandyPhone).

## NeoForge 1.21.11, NeoForge 1.21.1 and Forge 1.20.1 servers

1. Use **Minecraft 1.21.11 or 1.21.1 + NeoForge** with Java 21, or **Minecraft 1.20.1 + Forge** with Java 17.
2. Put the HandyPhone jar for that loader (`handyphone-<version>-neoforge-1.21.11.jar`, `handyphone-<version>-neoforge-1.21.1.jar` or `handyphone-<version>-forge-1.20.1.jar`) in `mods/`.
3. (Optional) Add the NeoForge or Forge builds of **Simple Voice Chat** and **squaremap** or **BlueMap**.
4. Start the server: config and data go in the same places as on Fabric. Commands are the same (op level 3).
5. Players install the same jar on their client.

Pasting an image with Ctrl+V isn't available on 1.21.11, 1.21.1 and 1.20.1 (Fabric too) (dragging the file into the game window works).

Singleplayer works out of the box, and so does a LAN world: whoever **hosts** runs the phone service (and, for the real-terrain map, needs squaremap or BlueMap).

## Paper server

1. Use **Paper 26.4** (Java 25; Paper itself is still alpha on 26.4), **Paper 26.3** (Java 25) or **Paper 1.21.11** (Java 21).
2. Put the HandyPhone **plugin** jar (`handyphone-<version>-paper-26.4.jar`, `-paper-26.3.jar` or `-paper-1.21.11.jar`) in `plugins/`.
3. Start the server. The config is created at `plugins/HandyPhone/handyphone-server.json`.
   Coming from a Fabric or NeoForge server? **Copy** your old `config/handyphone-server.json` there: the `config/` folder is ignored on Paper.
4. Players install the matching HandyPhone mod on their client (**Fabric 26.4**, **Fabric 26.3**, or **Fabric / NeoForge 1.21.11**).

Things that differ on Paper:

- **Players without the mod do not get a phone** (no number is created for them; this is the same on Fabric).
- **Plugin channel limit.** Since 1.8.1, HandyPhone uses only **2** plugin-messaging channels when the server and the player both have 1.8.1 or newer (103 with older versions). Paper allows **128** per player by default. If a big modpack still goes over it, add this to your server start command: `-Dpaper.pluginMessageChannelLimit=256` on Paper 26.x, or `-Dpaper.disableChannelLimit=true` on Paper 1.21.11.
- **AuthMe integration (optional, 1.7).** If **AuthMe** is installed, HandyPhone waits for the player to run `/login`. Before logging in, the player cannot use the phone and is treated as offline (calls ring out, messages wait), so nobody can use another player's number on an offline-mode server. **Fails closed:** if AuthMe is installed but its API cannot be read, phones stay locked (never open to everyone). Servers without AuthMe are unaffected.
- **Not supported:** Folia (`folia-supported: false`) and `/reload`. Restart the server instead.
- **Saving:** the plugin saves in the background and cannot detect `/save-all flush`. It saves everything when the server (or plugin) stops.
- **Commands** need the permission `handyphone.admin`, and work from a player or the console only (not from command blocks).
  See [Commands and Permissions](Commands-and-Permissions).

## Players without the mod

- Everyone can still join: HandyPhone never blocks vanilla clients.
- They get no phone and **no phone number**, on Fabric and on Paper alike: the server only creates an account for clients that announce the HandyPhone channels.
- On a server with no HandyPhone at all, a player who *has* the mod still gets the Camera, and the photos stay only on their computer
  (see [Features](Features#camera-and-gallery)).

## Optional add-ons

### Simple Voice Chat (calls)

- Needed on the **server and on every player** that wants calls. Without it, the Phone app says calls are unavailable and everything else
  keeps working.
- HandyPhone was built against the Simple Voice Chat API **2.6.27**.
- Call audio is relayed by the server. **HandyPhone does not record it.** (A different plugin on your server could.)
- Call voices get their own volume slider in Simple Voice Chat, in the category **"Phone calls"** (registered once for everyone, so it is always in English).
- **Voice messages (1.7) also need it** on both server and player (stored in `<world>/handyphone/voice/`; see [Configuration](Configuration#voice-messages)).
- **Clips (1.6) also use it:** with Simple Voice Chat on the player's client, a video clip records the voices of the player and of people nearby. Calls themselves are never recorded.
  `clipVoiceRecording=false` asks phones to leave voices out (see [Configuration](Configuration#video-clips)).
- Turn calls off with `callsEnabled` (see [Configuration](Configuration#calls)).

### squaremap (real terrain in the Map app)

- Install it **where the world is hosted** (the server, or the host player on LAN).
- HandyPhone reads the PNG tiles squaremap already writes and sends them to the player in pieces. Without squaremap, the Map app shows a plain grid
  and tells the player.
- On a world that existed before squaremap was installed, run `/map fullrender` once (as an operator) to draw everything. On a new world the
  terrain shows up within about a minute of squaremap drawing it.
- The Map app only shows the dimension the player is in.
- squaremap shows **everything already explored**, including hidden bases. Limit it with `mapTilesEnabled` / `mapRadiusBlocks`
  (see [Configuration](Configuration#map-and-location)).

### BlueMap (real terrain in the Map app)

*New in 1.8.1.*
- Install it **where the world is hosted**, like squaremap. HandyPhone reads the low-resolution tiles BlueMap already renders (one pixel per block up close)
  and adds the relief from BlueMap's height data. It renders nothing itself. It also brings real terrain to **Minecraft 26.4**, which has no squaremap yet.
- **First start:** BlueMap renders nothing until you accept its download: set `accept-download: true` in BlueMap's `core.conf` and restart.
- BlueMap must store its maps as **files** (the default, `bluemap/web/maps`). With SQL storage, or another storage folder, the phone can't read them and uses squaremap.
- **Both installed?** `mapSource` decides ([Configuration](Configuration#map-and-location)). With `auto` (the default), squaremap is used whenever it has tiles
  for that dimension, and BlueMap only where squaremap has none (since 1.8.2; in 1.8.1 BlueMap came first). Prefer BlueMap? Set `mapSource` to `bluemap`.
- Each dimension uses its BlueMap map. If a world has several (a caves map, say), the first in BlueMap's order is used; pick another with `bluemapMaps`.
  The server log says which map it chose ("BlueMap map for minecraft:overworld: ...").
- If the server stops while BlueMap is rendering, some tiles can stay half drawn: run `/bluemap force-update` once.
- **Updates take a few minutes.** BlueMap only redraws a chunk after the game saves it to disk, then waits `update-cooldown` (60 s by default) and its
  render queue, so a new build shows up on the phone a few minutes later (the Map says so with a small line). For faster updates, set
  `update-cooldown: 10` to `15` (recent BlueMap versions; older ones have no such option) and raise `render-thread-count` (for example to `2`) in BlueMap's `core.conf`; both cost more server CPU.
- **Minecraft 1.21.1:** BlueMap 5.7 only updates the Map when the server saves the world; on this version we recommend squaremap.
- Like squaremap, the Map shows **everything already rendered to every player**, even if your BlueMap web map was only for admins. Limit it with
  `mapTilesEnabled` / `mapRadiusBlocks`.

## First-start checklist

- [ ] Server starts and the log shows no HandyPhone `error` lines.
- [ ] `config/handyphone-server.json` (or `plugins/HandyPhone/handyphone-server.json`) exists. Read the options and decide on photos, computer uploads, map and calls.
- [ ] You know that **you can read everything** players send (see [Moderation and Privacy](Moderation-and-Privacy)). Tell your players.
- [ ] Online mode is on (`online-mode=true`). On an offline-mode server anyone can join with another person's UUID and read that person's phone.
- [ ] Back up `<world>/handyphone/` together with the world.

## Updating and old names

- Config changes are read **only when the server starts**. There is no reload command: edit the file and restart.
- The file is **rewritten on every start**: new options from newer versions appear with their defaults, and out-of-range numbers are clamped (see
  [Configuration](Configuration)). Anything you typed into `_leia_me` is not kept.
- The mod was renamed from "BlockPhone" before release. If an old `<world>/blockphone/` folder or `config/blockphone-server.json` exists, the
  mod renames it for you on startup.
- Mixing versions: a 1.8 server works with clients from 1.0.2-beta on (older clients simply don't get the new features: 1.7 clients keep voice-only calls, voice messages arrive as a short text asking to update, a clip reaches a 1.5 client as a picture, and 1.4 clients don't see group invites), and a newer client
  on an older server hides what that server can't do. A new MAJOR version (2.0.0) would be the one that breaks this. The Paper plugin always has
  the same version number as the mod.
- If you go back to an older version after 1.3, photos that players deleted but that were still in chats show up in their gallery again (nothing breaks).
- **Don't go back to 1.4 after running 1.5 or newer:** 1.4 ignores group invites and the "only sees from when they joined" rule, so members who joined by invite would see the older history.
- Upgrading from 1.4, 1.5 or 1.6 needs nothing: new options (`avatarAllowComputerPhotos`, clip, voice message and weather options) are added to your config with their defaults, and new folders (`avatars/`, `clips/`, `voice/`) are created when needed.
  A config file created by 1.4 keeps `"feedPhotoSource": "camera"` (the default became `"any"` in 1.5): change it by hand if you want the new default.

## Performance

The phone costs nothing for players who have it put away. Saving is done off the main server thread, and the server work per player per tick is constant.
For raw connection floods use `rate-limit` in `server.properties`: HandyPhone's own limits protect the cost of *answering* packets, not the
connection itself.
