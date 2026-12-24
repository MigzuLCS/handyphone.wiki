# Migzu's HandyPhone

**A real 3D phone in every player's hand, made for multiplayer servers.** Players press **Z** and pull out a phone: messages and group chats,
photos and short video clips, a map with live location, voice and video calls, a public photo feed for the server (**scroll.in**) and more. The server stores everything and stays in charge; the client only draws and captures.

This wiki is written for **server owners first** (setup, config, commands, privacy), then for players.

> Current version: **1.8.2**. Author: **Migzu**.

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

- CurseForge (mod): <https://www.curseforge.com/minecraft/mc-mods/handyphone>
- Modrinth (mod and Paper plugin): <https://modrinth.com/mod/handyphone> (use this link: it doesn't show up in Modrinth's search yet)
- CurseForge (Paper plugin): <https://www.curseforge.com/minecraft/bukkit-plugins/handyphone-server-plugin>
- Source snapshots per version (code is visible, All Rights Reserved): <https://github.com/MigzuLCS/handyphone>
- Bugs and ideas: <https://github.com/MigzuLCS/handyphone/issues>

## What's new

- **1.8:** video calls, a tour for every app, BlueMap terrain on the Map, live scroll.in and options for server owners to limit the Map.
- **1.7:** voice messages, ringtones and sound modes, and the Weather and Music apps.

How everything works: [Features](Features). Every version so far: [Roadmap](Roadmap#-already-out).

## Support

Migzu is just getting started in modding. You can support development on [Ko-fi](https://ko-fi.com/migzu).

*Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*
