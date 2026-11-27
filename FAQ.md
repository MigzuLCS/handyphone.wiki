# FAQ

## For server owners

**Does my server need the mod?**
Yes. The server stores everything and delivers messages. On a **Fabric** server install the mod; on a **Paper** server install the HandyPhone plugin. Players always need the Fabric mod. See [Server Setup](Server-Setup).

**Can I run it on Spigot, Forge, NeoForge, Folia or Bedrock?**
Not now. Supported servers: Fabric and Paper 26.3 (Folia and `/reload` are not supported on Paper). NeoForge may come later; Bedrock isn't planned.

**Where are the settings?**
`config/handyphone-server.json` on Fabric, `plugins/HandyPhone/handyphone-server.json` on Paper. See [Configuration](Configuration). Changes need a server restart.

**I edited the config and some features turned off. Why?**
If the file has a JSON error, HandyPhone turns photos, computer upload, live location, map tiles, location messages, calls and scroll.in **off** and logs an `error`, instead of guessing.
Fix the file and restart. It does not overwrite your file.

**Where is the data? Can I back it up or move it?**
`<world>/handyphone/`, the same on Fabric and Paper. Back it up with the world. To move between Fabric and Paper, keep the world folder and copy the config file. See [Moderation and Privacy](Moderation-and-Privacy#where-the-data-lives).

**Can I read my players' messages and photos?**
Yes, they're stored unencrypted. Tell your players. See [Moderation and Privacy](Moderation-and-Privacy).

**A player is spamming or sent something bad. What do I do?**
`/handyphone mute <player> [minutes]` to stop them, `/handyphone info <player>` to look, `/handyphone wipe <player>` to remove what they sent (it archives the evidence first). See [Commands and Permissions](Commands-and-Permissions).

**Who can use `/handyphone`?**
Fabric: op level 3. Paper: the permission `handyphone.admin` (default op), from a player or the console. Not from command blocks.

**A player without the mod joined. Is that a problem?**
No. They just don't get a phone. (On a Fabric server they still join normally.)

**How do I turn photos / calls / the map off?**
Set `photosEnabled`, `callsEnabled`, `mapTilesEnabled` (and `liveLocationEnabled`, `locationMessagesEnabled`, `allowComputerUpload`) to `false` and restart. Turning photos off does **not** hide photos already in chats: use `wipe`.

**What is scroll.in?**
A public photo feed for the whole server (new in 1.4): players post photos they took with the phone's Camera, with a caption, and everyone can like and comment.
Authors show by their Minecraft name (never their phone number) and posts never say where a photo was taken. See [Features](Features#scrollin).

**How do I turn scroll.in off or limit it?**
`"publicFeed": false` turns it off (the icon disappears). `feedPostsPerDay` (default 10) and `feedMaxPosts` (default 2000) limit it, and
`feedPhotoSource` chooses between Camera photos only (`camera`, default) or also pictures from the computer (`any`). See [Configuration](Configuration#scrollin).

**Someone posted something bad on scroll.in.**
Players can report it from the post's "⋮" menu; you get a notice in the phone and see the queue with `/handyphone reports`. Remove a post with
`/handyphone post remove <id>` (it archives the evidence first), or keep it with `/handyphone reports dismiss <id>`. `mute` stops someone from posting
and commenting; `wipe` removes everything they posted. See [Moderation and Privacy](Moderation-and-Privacy#scrollin-reports-and-removal).

**Is `allowComputerUpload=false` a security setting?**
No, it's a convenience. A modified client can still declare an upload as a camera photo. What actually limits abuse is the server's validation (decoded and re-encoded JPEG, max 640 px / 200 KB), the quota and the rate limits.

**The map shows only a grid.**
You need **squaremap** on the server (or on whoever hosts the world). On an older world, run `/map fullrender` once. On a new world wait about a minute. Also check `mapTilesEnabled` and `mapRadiusBlocks`.

**Calls say "unavailable".**
Calls need **Simple Voice Chat** on the server and on the player, and `callsEnabled` must be `true`. The server relays the audio; HandyPhone doesn't record it.

**`mapRadiusBlocks` set to 64 still shows a big area.**
The smallest map tile is 512 blocks, so the effective minimum is about 512.

**The server is lagging because of the phone?**
It shouldn't: the phone costs nothing for players who have it put away, saving runs off the main thread, and a player's packets are budgeted. If you see an issue, open one on GitHub with your `latest.log`.

**Paper says I'm over the plugin channel limit.**
Start Paper with `-Dpaper.pluginMessageChannelLimit=256`.

## For players

**Do I need an item?**
No. Every player always has a phone. Press **Z**.

**What if another mod uses Z?**
The phone tells you in chat. Change the key in Controls, or in the phone: Settings > Shortcut key.

**Can I use it while walking?**
Yes: the phone stays in your hand and the camera follows the mouse. Scroll to move the highlight, left click to tap, right click to go back, middle click to expand it for typing. See [Features](Features).

**Can other players see my phone? Can they see my screen?**
They see the phone in your hand but only a still picture of your style, **never your screen**. Turn it off in Settings > Privacy > "Show to others".

**Can the server owner read my messages?**
Yes. Don't send anything you wouldn't want the owner to see.

**What happens if someone blocks me?**
You won't be told. Your messages simply aren't shown to them.

**Where are my photos on my computer?**
Photos you save: `screenshots/handyphone`. The automatic copies of photos you take: `handyphone/photos` (one folder per server, up to 500 MB). Settings > Privacy has a button to open that folder and a switch to stop the copies.

**It's a server without HandyPhone: does the camera work?**
Yes. The camera works and the Gallery becomes "On this computer". There is no messaging.

**What languages are available?**
English, Português, Español, Français, Deutsch and Русский (the phone follows your game language). Translations other than English and Portuguese were made with AI help; mistakes can be reported on GitHub.

**Does it work with shaders?**
Yes, with Iris and Sodium. With a shader, the Camera app shows the phone without the shader's shading while it's open.

**Can I put it in a modpack, or make videos and add-ons?**
Yes, as long as the pack downloads the mod from Modrinth or CurseForge (don't re-upload the file). Videos and add-ons are welcome: credit the mod and link to it. See the license in the repository for details.

**Forge, NeoForge, Bedrock, older Minecraft?**
Not now. Fabric clients on Minecraft 26.3.

## Where to get help

Open an issue: <https://github.com/MigzuLCS/handyphone/issues>. Support development: <https://ko-fi.com/migzu>.
