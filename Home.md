🇷🇺 [Русская версия](Главная)

# Custom Rust Map Generator

A Harmony mod for Rust that generates semi-custom maps with the vanilla generator: roads, rivers, biomes, monuments, your own RustEdit monuments and more. Comes with a launcher and a config editor in the browser.

The mod hooks into the vanilla Rust map generator through Harmony and changes its parameters on the fly. The map stays procedural, but you control roads, rivers, monuments, biomes and more.

> ⚠️ **The mod is for map generation only.** Once the map is saved, the mod renders a preview and **shuts the server down**, so it must never stay in the `HarmonyMods` of a live server. The launcher takes care of that: it puts the mod into the server only for the time of a generation.
>
> Then put the generated `.map` on your live server: see [Using the map on a live server](Using-the-map-on-a-live-server).

## Quick start
1. Download `CustomGenerator-<version>.zip` from [Releases](https://github.com/hammzat/HarmonyCustomGenerator/releases/latest) and unpack it into any folder.
2. Run `CustomGeneratorLauncher.exe`: the config editor opens in your browser.
3. On the **Generate** tab set your Rust server folder, pick a size and a seed and press **Save & generate**.

Details: [Installation](Installation) and [First run and generation](First-run-and-generation).

## Pages
**Getting started**
- [Installation](Installation)
- [First run and generation](First-run-and-generation)
- [Using the map on a live server](Using-the-map-on-a-live-server)
- [Config basics](Config-basics): language, config editor, updates, errors

**Settings**
- [Map Settings](Map-Settings): size limits, map name and folder
- [Map image](Map-image): the preview
- [Main Generator](Main-Generator): land shape and volcano, roads, rails, rivers, tunnels, decor, blocked prefabs, tiers and biomes
- [Monuments](Monuments): counts, distances, filters, prefab selection, oil rigs
- [Map requirements](Map-requirements): monuments the map must have, reroll until it does

**Your own monuments**
- [Custom monuments](Custom-monuments): new monuments with their terrain
- [Monument swap](Monument-swap): replace vanilla monuments
- [Live server: RustEdit IO](Live-server-RustEdit-IO): wires on the live server
- [Examples and templates](Examples-and-templates): ready-made swap files

**Help**
- [FAQ](FAQ)
- [Recipes](Recipes)
- [Troubleshooting](Troubleshooting)
