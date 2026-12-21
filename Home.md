# Migzu's HandyPhone

**A real 3D phone in every player's hand, made for multiplayer servers.** Players press **Z** and pull out a phone: messages and group chats,
photos and short video clips, a map with live location, voice calls, a public photo feed for the server (**scroll.in**) and more. The server stores everything and stays in charge; the client only draws and captures.

This wiki is written for **server owners first** (setup, config, commands, privacy), then for players.

> Current version: **1.6.0**. Author: **Migzu**.

## Start here

| I want to... | Go to |
|---|---|
| Install it on my server (Fabric, NeoForge, Forge or Paper) | [Server Setup](Server-Setup) |
| Change what is allowed (photos, video clips, map, calls, scroll.in, profile photos, limits) | [Configuration](Configuration) |
| Mute, inspect or wipe a player's phone; remove scroll.in posts, clips and profile photos; handle reports | [Commands and Permissions](Commands-and-Permissions) |
| Know what the server can read, and what is stored where | [Moderation and Privacy](Moderation-and-Privacy) |
| See what the phone can do and how to use it | [Features](Features) |
| Quick answers | [FAQ](FAQ) |

## Supported versions

| Part | Requirement |
|---|---|
| Minecraft + loader | **26.4 Fabric** (also 26.4.1, Java 25), **26.3 Fabric** (Java 25), **1.21.11 Fabric or NeoForge** (Java 21), **1.21.1 Fabric or NeoForge** (Java 21) or **1.20.1 Fabric or Forge** (Java 17). Same features on all of them. |
| Player client | The HandyPhone mod for your version and loader (on Fabric, also **Fabric Loader** — 0.20.1+ on 26.3, 0.18+ on 1.21.11, 0.16+ on 1.21.1, 0.15+ on 1.20.1 — and **Fabric API**). Every player who wants a phone needs the mod. |
| Server, option A | A server with the HandyPhone mod, on the **same Minecraft version and loader** as the players |
| Server, option B | A **Paper 26.4, 26.3 or 1.21.11** server with the **HandyPhone plugin** (server side only; players use the mod for that version). Paper 26.4 is still an alpha build. |
| Optional: voice calls | [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) on the server **and** on every player |
| Optional: real terrain in the Map app | [squaremap](https://modrinth.com/plugin/squaremap) or, since 1.8.1, [BlueMap](https://modrinth.com/plugin/bluemap) on the server (or on whoever hosts the world) |
| Works with | Sodium and Iris (shaders included); Oculus and Embeddium on Forge 1.20.1 |

Not supported: Bedrock; Folia and `/reload` on Paper; the Paper plugin on 1.21.1 or 1.20.1. See the [FAQ](FAQ).

## Downloads

- Modrinth: coming soon (the project is still under review there)
- CurseForge (mod): <https://www.curseforge.com/minecraft/mc-mods/handyphone>
- Paper plugin: **available on Modrinth soon** (until the Modrinth project is approved there is no download link)
- Source snapshots per version (code is visible, All Rights Reserved): <https://github.com/MigzuLCS/handyphone>
- Bugs and ideas: <https://github.com/MigzuLCS/handyphone/issues>

## New: Minecraft 1.21.11

HandyPhone 1.6.0 now runs on **Fabric 1.21.11** and **NeoForge 1.21.11**, with every feature (clips included), besides **NeoForge 1.21.1** and **Forge 1.20.1**.
Server and players use the same Minecraft version and loader. Setup: [Server Setup](Server-Setup).

## New in 1.6: video clips

The Camera has a **Video** mode: players record clips of up to **15 seconds** with the game's sound and, with Simple Voice Chat, the voices of the people
nearby. Clips live in the Gallery (with their own quota), can be sent in chats and groups, and play right inside scroll.in posts. An animated GIF dragged
into the game becomes a silent clip.

- For players: [Features](Features#video-clips).
- For owners: the clip options are in [Configuration](Configuration#video-clips); removing one is [`/handyphone clip remove`](Commands-and-Permissions#clip-remove);
  what a clip records (including voices) is explained in [Moderation and Privacy](Moderation-and-Privacy#video-clips).

Players on 1.5 or older still get messages and posts that contain a clip: they just see the clip's thumbnail as a photo.

## New in 1.5: groups with invites, profile photos, wallpapers

- **Groups work with invites:** creating a group invites people, and nobody is added without accepting. Groups have an owner. See [Features](Features#messages).
- **Profile photos** for players and groups, cropped by the server; the server owner decides whether pictures from the computer are allowed
  (`avatarAllowComputerPhotos`, see [Configuration](Configuration#profile-photos)).
- **Wallpapers** (ready-made or any photo), a welcome tour the first time the phone is pulled out, notification dots next to the hotbar, a pixel-art hand
  cursor and a Gallery split by day. In December the phone dresses up for the holidays.
- `feedPhotoSource` now defaults to `any` on new servers.

## New in 1.4: scroll.in

**scroll.in** is a public photo feed for your server. Players post photos they took with the phone's Camera, with a caption; everyone on the
server sees them, likes them and comments. The author shows up by their **Minecraft name, never their phone number**, and a post never says where
the photo was taken.

- For players: how it works in [Features](Features#scrollin).
- For owners: turn it off or limit it in [Configuration](Configuration#scrollin); reports and removal in
  [Commands and Permissions](Commands-and-Permissions#post-remove) and [Moderation and Privacy](Moderation-and-Privacy#scrollin-reports-and-removal).

Players and the server both need 1.4. On an older server the scroll.in icon simply doesn't appear.

## Support

Migzu is just getting started in modding. You can support development on [Ko-fi](https://ko-fi.com/migzu).

*Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*
