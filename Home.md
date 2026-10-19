# Motorcade

Motorcade adds buildable, drivable vehicles to Minecraft.

You craft a frame, an engine and wheels, assemble them on a block, and a real vehicle appears that you can drive with the movement keys you already use. Swap the parts and the handling changes measurably: a heavier frame accelerates worse but corners better, a bigger wheel climbs higher steps, a stronger engine pushes a higher top speed.

There is **no fuel system**. A vehicle never runs out and can be left indefinitely.

Source: <https://github.com/codex-skd/motorcade>
Issues: <https://github.com/codex-skd/motorcade/issues>

## Versions

| Minecraft | Loader | Motorcade | Branch |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259 | 0.0.0-beta.3 | `minecraft/1.21.1/neoforge-21.1.259/main` |

NeoForge only, and 1.21.1 only.

## Requirements

| | |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | 21.1.259 or newer |
| Java | 21 |
| **Vellumli** | **required**, 1.0.0 or newer — it powers the in-game guide book |

Vellumli is a hard dependency on both client and server. Nothing else is needed.

## What it adds

| | |
| --- | --- |
| Blocks | 15 |
| Items | 20 (7 parts and tools, plus 13 block items) |
| Vehicles | 33 frames, 10 wheels, 7 engines |
| Attachments | 4 front, 14 rear |
| Recipes | 75, most of them on the mod's own Auto Mechanic Table |
| Prefab vehicles | 33 ready-made ones in the *Prefabs* creative tab |
| Config files | **none** |

All balance is built in: the mod writes **no config file**. Pack authors tune it with data packs, not settings.

## The short version

1. Craft an **Auto Mechanic Table** and craft your parts on it.
2. Place an **Automobile Assembler**.
3. Put a frame, then an engine, then **four** wheels of the same kind into the assembler. The vehicle appears on the last part.
4. Right-click it to get in, then use **W**/**S**/**A**/**D**.
5. Hit it with a **crowbar** to strip it back into parts.

Attachments go on the finished vehicle, not in the assembler. Full details in [Getting Started](Getting-Started).

## In development

This is `0.0.0-beta.1`, the first public build of the port. It was verified on a development server but has not had a full in-game playthrough yet.

## Where to start

- [Getting Started](Getting-Started) — the build loop, end to end.
- [Parts](Parts) — frames, wheels, engines, and what each one does to the handling.
- [Attachments](Attachments) — the front and rear ones.
- [Driving](Driving) — controls, drift, turbo and burnout.
- [Roads and Terrain](Roads-and-Terrain) — slopes, dash panels, off-road tiles, autopilot signs and launch gel.
- [The Guide Book](The-Guide-Book) — the in-game manual that ships with the mod.
- [Compatibility](Compatibility) — including the multiplayer caveat.
- [Credits and License](Credits-and-License).

---

Motorcade is a port of [Automobility](https://www.curseforge.com/minecraft/mc-mods/automobility) by FoundationGames, released under the MIT License. Not affiliated with or endorsed by the original author.
