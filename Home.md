# Migzu's HandyPhone

**A real 3D phone in every player's hand, made for multiplayer servers.** Players press **Z** and pull out a phone: messages and group chats,
photos, a map with live location, voice calls, a public photo feed for the server (**scroll.in**) and more. The server stores everything and stays in charge; the client only draws and captures.

This wiki is written for **server owners first** (setup, config, commands, privacy), then for players.

> Current version: **1.4.0-beta**. Author: **Migzu**.

## Start here

| I want to... | Go to |
|---|---|
| Install it on my server (Fabric or Paper) | [Server Setup](Server-Setup) |
| Change what is allowed (photos, map, calls, scroll.in, limits) | [Configuration](Configuration) |
| Mute, inspect or wipe a player's phone; remove scroll.in posts and handle reports | [Commands and Permissions](Commands-and-Permissions) |
| Know what the server can read, and what is stored where | [Moderation and Privacy](Moderation-and-Privacy) |
| See what the phone can do and how to use it | [Features](Features) |
| Quick answers | [FAQ](FAQ) |

## Supported versions

| Part | Requirement |
|---|---|
| Minecraft | **26.3** |
| Java | **25** (the mod declares `java >= 25`) |
| Player client | **Fabric Loader 0.20.1 or newer** + **Fabric API** + the HandyPhone mod. Every player who wants a phone needs the mod. |
| Server, option A | A **Fabric** server with the HandyPhone mod |
| Server, option B | A **Paper 26.3** server with the **HandyPhone plugin** (server side only; players still use the Fabric mod) |
| Optional: voice calls | [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) on the server **and** on every player |
| Optional: real terrain in the Map app | [squaremap](https://modrinth.com/plugin/squaremap) on the server (or on whoever hosts the world) |
| Works with | Sodium and Iris (shaders included) |

Not supported: Forge, NeoForge and Bedrock; Folia and `/reload` on Paper. See the [FAQ](FAQ).

## Downloads

- Modrinth: <https://modrinth.com/mod/handyphone> (the project is still under review there)
- CurseForge (mod): <https://www.curseforge.com/minecraft/mc-mods/handyphone>
- Paper plugin: **available on Modrinth soon** (until the Modrinth project is approved there is no download link)
- Source snapshots per version (code is visible, All Rights Reserved): <https://github.com/MigzuLCS/handyphone>
- Bugs and ideas: <https://github.com/MigzuLCS/handyphone/issues>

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
