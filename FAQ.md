# FAQ

## For server owners

**Does my server need the mod?**
Yes. The server stores everything and delivers messages. On a **Fabric**, **NeoForge** or **Forge** server install the mod; on a **Paper** server install the HandyPhone plugin. Players always need the mod for their version and loader. See [Server Setup](Server-Setup).

**Which versions and servers are supported?**
Fabric 26.4 (also 26.4.1), 26.3, 1.21.11, 1.21.1 and 1.20.1, NeoForge 1.21.11 and 1.21.1, and Forge 1.20.1 (mod on the server and the players), and Paper 26.4, 26.3 and 1.21.11 (plugin; players use the mod for that version). Paper 26.4 itself is still an alpha build. Spigot, Folia, `/reload` on Paper and Bedrock aren't supported.

**Where are the settings?**
`config/handyphone-server.json` on Fabric, NeoForge and Forge, `plugins/HandyPhone/handyphone-server.json` on Paper. See [Configuration](Configuration). Changes need a server restart.

**I edited the config and some features turned off. Why?**
If the file has a JSON error, HandyPhone turns photos, computer upload, live location, map tiles, location messages, calls, scroll.in, video clips, voice recording in clips and GIF upload **off** and logs an `error`, instead of guessing.
Fix the file and restart. It does not overwrite your file.

**Where is the data? Can I back it up or move it?**
`<world>/handyphone/`, the same on Fabric and Paper. Back it up with the world. To move between Fabric and Paper, keep the world folder and copy the config file. See [Moderation and Privacy](Moderation-and-Privacy#where-the-data-lives).

**Can I read my players' messages and photos?**
Yes, they're stored unencrypted. Tell your players. See [Moderation and Privacy](Moderation-and-Privacy).

**A player is spamming or sent something bad. What do I do?**
`/handyphone mute <player> [minutes]` to stop them, `/handyphone info <player>` to look, `/handyphone wipe <player>` to remove what they sent (it archives the evidence first). See [Commands and Permissions](Commands-and-Permissions).

**Who can use `/handyphone`?**
Fabric, NeoForge and Forge: op level 3. Paper: the permission `handyphone.admin` (default op), from a player or the console. Not from command blocks.

**A player without the mod joined. Is that a problem?**
No. They just don't get a phone. (On a Fabric, NeoForge or Forge server they still join normally.)

**How do I turn photos / clips / calls / the map off?**
Set `photosEnabled`, `clipsEnabled`, `callsEnabled`, `mapTilesEnabled` (and `liveLocationEnabled`, `locationMessagesEnabled`, `allowComputerUpload`) to `false` and restart. Turning photos or clips off does **not** hide the ones already in chats: use `wipe` or [`clip remove`](Commands-and-Permissions#clip-remove).

**What is scroll.in?**
A public photo feed for the whole server (new in 1.4): players post photos they took with the phone's Camera, with a caption, and everyone can like and comment.
Authors show by their Minecraft name (never their phone number) and posts never say where a photo was taken. See [Features](Features#scrollin).

**What are video clips? Do they record voices?**
Since 1.6 players can record clips of up to 15 seconds in the Camera's Video mode (at most 4 MB each, with a quota of their own). A clip records the game's sound and, with Simple Voice Chat, the voices
of the player and of the people nearby. The audio relayed by a HandyPhone call is never recorded, but someone nearby who is talking on a call is heard like any nearby voice. `clipVoiceRecording=false` asks phones to leave voices out
(a convenience, not protection). See [Configuration](Configuration#video-clips) and [Moderation and Privacy](Moderation-and-Privacy#video-clips).

**How do I remove a clip or a profile photo?**
`/handyphone clip remove <id>`, `/handyphone avatar remove <player>` and `/handyphone avatar remove-group <id>` (each archives the evidence first). `wipe` covers a player's clips and profile photos too.
See [Commands and Permissions](Commands-and-Permissions#clip-remove).

**Can I stop players from using computer pictures or GIFs?**
`allowComputerUpload` (photos), `allowComputerGifs` (GIFs), `feedPhotoSource` (scroll.in) and `avatarAllowComputerPhotos` (profile photos). All four are conveniences, not protection: a modified client can claim a picture came from the Camera.

**How do I turn scroll.in off or limit it?**
`"publicFeed": false` turns it off (the icon disappears). `feedPostsPerDay` (default 10) and `feedMaxPosts` (default 2000) limit it, and
`feedPhotoSource` chooses between also accepting pictures from the computer (`any`, the default since 1.5) or Camera photos only (`camera`; a config file from 1.4 keeps it). See [Configuration](Configuration#scrollin).

**Someone posted something bad on scroll.in.**
Players can report it from the post's "⋮" menu; you get a notice in the phone and see the queue with `/handyphone reports`. Remove a post with
`/handyphone post remove <id>` (it archives the evidence first), or keep it with `/handyphone reports dismiss <id>`. `mute` stops someone from posting
and commenting; `wipe` removes everything they posted. See [Moderation and Privacy](Moderation-and-Privacy#scrollin-reports-and-removal).

**Is `allowComputerUpload=false` a security setting?**
No, it's a convenience. A modified client can still declare an upload as a camera photo. What actually limits abuse is the server's validation (decoded and re-encoded JPEG, max 640 px / 200 KB), the quota and the rate limits.

**The map shows only a grid.**
You need **squaremap** or, since 1.8.1, **BlueMap** on the server (or on whoever hosts the world). With squaremap on an older world, run `/map fullrender` once; on a new world wait about a minute. With BlueMap, first set `accept-download: true` in its `core.conf` (it renders nothing until then), then wait for it to render (`/bluemap` shows the progress) and check it stores maps as files (the default). Also check `mapTilesEnabled`, `mapRadiusBlocks` and `mapSource`.

**The map has holes or half-drawn squares (BlueMap).**
If the server stopped while BlueMap was rendering, some of its tiles can stay half drawn. Run `/bluemap force-update` once.

**Something I built doesn't show up on the map yet (BlueMap).**
BlueMap redraws only after the world saves the chunk and its own queue gets to it, so it takes a few minutes. Server owners can speed it up in BlueMap's `core.conf`: `update-cooldown: 10` (or 15, in recent BlueMap versions) and a higher `render-thread-count`. On Minecraft 1.21.1, BlueMap 5.7 only updates when the server saves the world; squaremap is recommended there.

**Calls say "unavailable".**
Calls need **Simple Voice Chat** on the server and on the player, and `callsEnabled` must be `true`. The server relays the audio; HandyPhone doesn't record it.

**`mapRadiusBlocks` set to 64 still shows a big area.**
The smallest map tile is 512 blocks, so the effective minimum is about 512.

**The server is lagging because of the phone?**
It shouldn't: the phone costs nothing for players who have it put away, saving runs off the main thread, and a player's packets are budgeted. If you see an issue, open one on GitHub with your `latest.log`.

**Paper says I'm over the plugin channel limit.**
Update to 1.8.1 or newer on the server **and** on the players: the phone then uses 2 channels per player instead of 103. Paper's default limit is 128, so a big modpack can still reach it with older versions or because of other mods. In that case, start Paper with `-Dpaper.pluginMessageChannelLimit=256` on Paper 26.x, or `-Dpaper.disableChannelLimit=true` on Paper 1.21.11.

**Do old clients still work on a newer server?**
Yes, from 1.0.2-beta on: they just don't get the new features. Players on 1.5 or older see a clip in a chat or on scroll.in as its thumbnail picture, and older clients don't see group invites or profile photos.
Don't downgrade a server from 1.5 to 1.4 after players joined groups by invite (1.4 would show them the older history).

## For players

**Can I record a video?**
Yes, if the server allows it: open the Camera, switch to **VIDEO** and tap the red button. Clips last up to 15 seconds and have their own space in the Gallery. Voices need Simple Voice Chat. See [Features](Features#video-clips).

**Can I turn a GIF into a clip?**
Drag the GIF file onto the game window with the phone expanded. It becomes a silent clip. Ctrl+V only works if the program you copied from places the GIF itself on the clipboard; animated WebP isn't supported.

**Do I need an item?**
No. Every player always has a phone. Press **Z**.

**What if another mod uses Z?**
The phone tells you in chat. Change the key in Controls, or in the phone: Settings > Shortcut key.

**The phone gets blurry when I expand it to type (Minecraft 1.20.1).**
That's the **Blur+** mod (common in big modpacks, like Prominence II). On 1.20.1 it blurs everything behind any menu, including the phone. Open `config/blur.json` in your instance folder, add `"dev.migzu.handyphone"` to the `blurExclusions` list and restart the game. On 1.21 and newer this doesn't happen.

**Can I use it while walking?**
Yes: the phone stays in your hand and the camera follows the mouse. Scroll to move the highlight, left click to tap, right click to go back, middle click to expand it for typing. See [Features](Features).

**Can other players see my phone? Can they see my screen?**
They see the phone in your hand but only a still picture of your style, **never your screen**. Turn it off in Settings > Privacy > "Show to others".

**Can the server owner read my messages?**
Yes. Don't send anything you wouldn't want the owner to see: that includes photos and **clips (with the voices they recorded)**.

**What happens if someone blocks me?**
You won't be told. Your messages simply aren't shown to them.

**I invited someone to a group and they never answered.**
Invites wait 7 days. If they decline you're not told, so it just stays pending: you can't tell a "no" from silence.

**Where are my photos on my computer?**
Photos you save: `screenshots/handyphone`. The automatic copies of photos you take: `handyphone/photos` (one folder per server, up to 500 MB). Settings > Privacy has a button to open that folder and a switch to stop the copies.

**It's a server without HandyPhone: does the camera work?**
Yes. The camera works and the Gallery becomes "On this computer". There is no messaging.

**Can I call or text people on other servers or worlds?**
No. Everything lives on the server you're playing on: your number, chats, photos and calls. Connecting players between servers would need HandyPhone's own servers running all the time, plus a lot of work on security, and that's too much for a project made by one person. So it isn't planned for now.

**What languages are available?**
English, Português, Español, Français, Deutsch, Русский and Türkçe (the phone follows your game language). Turkish was translated by WemmOrange. Spanish, French, German and Russian were made with AI help; mistakes can be reported on GitHub.

**Does it work with shaders?**
Yes, with Iris and Sodium. With a shader, the Camera app shows the phone without the shader's shading while it's open.

**Can I put it in a modpack, or make videos and add-ons?**
Yes, as long as the pack downloads the mod from Modrinth or CurseForge (don't re-upload the file). Videos and add-ons are welcome: credit the mod and link to it. See the license in the repository for details.

**Forge, NeoForge, Bedrock, older Minecraft?**
Fabric on 26.4, 26.4.1, 26.3, 1.21.11, 1.21.1 and 1.20.1, NeoForge on 1.21.11 and 1.21.1, and Forge on 1.20.1, all with the same features (on 1.21.11, 1.21.1 and 1.20.1, Ctrl+V image paste isn't available: drag the file into the window). Bedrock isn't planned.

## Where to get help

Open an issue: <https://github.com/MigzuLCS/handyphone/issues>. Support development: <https://ko-fi.com/migzu>.
