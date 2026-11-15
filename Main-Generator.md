🇷🇺 [Русская версия](Основной-генератор)

`Main Generator` (`Основной Генератор`)

## Roads and rails: `Road`, `Rail`

```json
"Road": {
  "ShouldChange": true,
  "Enabled": true,
  "GenerateRing": true,
  "GenerateSideMonuments": true,
  "GenerateSideObjects": false
}
```

| Key | Description |
|---|---|
| `ShouldChange` | Master switch for the block. With `false` everything else is ignored and roads (rails) are vanilla |
| `Enabled` | The ring road (ring rail). `false` means no ring on any map size |
| `GenerateRing` | Generate the ring on **any** map size. In vanilla the ring only appears on large maps |
| `GenerateSideMonuments` | Roadside (railside) monuments: gas stations, supermarkets, stations, etc. |
| `GenerateSideObjects` | **`Road` only.** Roadside objects. With `false` they aren't generated at all. For `Rail` this field does nothing |

> `Enabled` and `GenerateRing` control the **ring** only. Regular roads between monuments are always generated.

## Unique environment: `UniqueEnviroment`

```json
"UniqueEnviroment": {
  "ShouldChange": true,
  "GenerateOasis": true,
  "GenerateCanyons": true,
  "GenerateLakes": true
}
```
With `ShouldChange: true`, oases, canyons and lakes are turned on (`true`) or off (`false`) **on any map size**. In vanilla they only appear on maps of 4000–4500 and up. Jungle swamps aren't controlled here: configure them in [Monuments](Monuments) (`unique_environment/jungle`).

## Land shape: `Land shape`

```json
"Land shape": {
  "Land level (m)": 0,
  "Mountain height (1 = default)": 1,
  "Flat beaches (m)": 0,
  "Shallow shelf (m)": 0,
  "Fill inland sea": false,
  "Volcano height (m, 0 = none)": 0,
  "Volcano radius (m)": 450
}
```

The base terrain is reshaped right after the game makes it, before erosion, rivers, roads and monuments. Everything later is placed on the new shape, so monuments, beaches and biomes follow it.

| Key | Default | Description |
|---|---|---|
| `Land level (m)` | `0` | Raises (+) or lowers (-) the whole terrain against the sea, from -60 to 60. `+10` turns shallow water into land: bigger islands, fewer straits. `-10` floods the lowlands: smaller islands, and more of them. The map edge always stays ocean |
| `Mountain height (1 = default)` | `1` | Multiplies everything above sea level. `0.5` is low hills, `1.5` is tall mountains. From 0.2 to 3 |
| `Flat beaches (m)` | `0` | Land up to this height above the sea gets flatter, so coasts become wide beaches instead of slopes. `5`–`15` works well |
| `Shallow shelf (m)` | `0` | Water down to this depth gets shallower: a wide strip of shallow water along the coasts |
| `Fill inland sea` | `false` | Ground below sea level that isn't connected to the ocean (salt water lakes inside islands) is raised just above the sea |
| `Volcano height (m, 0 = none)` | `0` | A lone cone with a crater on the land point furthest from the water. `150`–`250` looks right. Its slopes are bare rock and gravel instead of the snow or grass of its height; the crater often fills with water |
| `Volcano radius (m)` | `450` | The cone's size. On a narrow island it's made smaller, so the cone stays on land |

The log shows what changed, for example `Land shape: land 33.6% -> 44.4%` and `Volcano: 220 m high, 500 m radius at (-219, 94)`.

> Land % is also in the [generation report](First-run-and-generation#generation-report), so you can compare against the vanilla map of the same seed.

## Rivers, powerlines, tunnels and more

| Key (EN) | Key (RU) | Default | Description |
|---|---|---|---|
| `Remove Rivers` | `Удалить реки` | `false` | No rivers |
| `River width scale (1 = default)` | `Множитель ширины рек (1 = по умолчанию)` | `1` | River width: `0.7` is narrower, `1.5` is wider. Must be above 0 |
| `Remove Car Wrecks around Road` | `Удалить разбитые префабы машин около дороги` | `false` | Remove wrecked cars along roads |
| `Allow building on road` | `Разрешить строительство на дорогах` | `false` | Allow building on roads: the mod lifts the building block on them |
| `Remove large powerlines` | `Удалить большие ЛЭП` | `false` | No large powerlines |
| `Remove tunnel entrances` | `Удалить входы в туннели` | `false` | Remove the underground railway entrances. The tunnels themselves stay |
| `Remove underground tunnels (also removes entrances)` | `Удалить подземные туннели (вместе со входами)` | `false` | Remove the underground railway entirely, entrances included |
| `No rail link to the metro` | `Без связи ЖД с метро` | `false` | The surface rail and the metro stay separate: the metro tunnels that climb up to the surface rail aren't built. Player entrances stay |
| `Max rivers (0 = vanilla)` | `Максимум рек (0 = как в игре)` | `0` | The game keeps at most 2 rivers (3 on maps over 4000); jungle rivers don't count. Up to 50. More rivers need room: a slope to start on and the spacing below |
| `Min distance between rivers (m)` | `Мин. расстояние между реками (м)` | `520` | Vanilla 520. Less lets more rivers fit |
| `Remove grass` | `Убрать траву` | `false` | The grass ground texture becomes dirt, so no grass grows. Changes the look of the map |

## Decor density: `Decor density (part of folder: multiplier)`

More or fewer decor and resources, by their folder under `assets/bundled/prefabs/autospawn/`:
```json
"Decor density (part of folder: multiplier)": {
  "decor/iceberg": 3,
  "resource/ores": 2,
  "decor/v3_rock_formations": 0.5
}
```
`2` is twice as many, `0.5` half, `0` none. The key is a part of the folder path, the first matching rule wins.

## Blocked prefabs: `Blocked prefabs`

Prefabs that never get on the map:
```json
"Blocked prefabs": ["decor/iceberg", "monument/cave/", "assets/bundled/prefabs/autospawn/monument/small/gas_station_1.prefab", "*wreck*"]
```
- A part of the path blocks everything that contains it; a full `assets/...prefab` path blocks exactly that prefab; `*` is any text. Case doesn't matter.
- A blocked prefab is taken out before it's placed, so it leaves no trace on the terrain (a blocked cave leaves no hole).
- [Custom monuments](Custom-monuments) and the [swap](Monument-swap) aren't affected.
- The [report](First-run-and-generation#generation-report) lists what each pattern blocked.

> To turn off a whole monument group (caves, swamps, ice lakes), set `Generate: false` on the group in [Monuments](Monuments) instead: then the group doesn't touch the terrain at all.

## Tiers and biomes: `Change percentages`

```json
"Change percentages": true,
"Tier Percentages (100 in total)": { "Tier0": 30, "Tier1": 30, "Tier2": 40 },
"Biome Percentages (Arid+Temperate+Tundra+Arctic = 100, Jungle is separate)": {
  "Arid": 40, "Temperate": 15, "Tundra": 15, "Arctic": 30, "Jungle": 50
}
```

- Percentages apply only with `"Change percentages": true`.
- **Tiers** (loot difficulty zones, from Tier0 near the map edge to Tier2 inland) add up to 100. If they don't, they're scaled proportionally, so 1/1/2 becomes 25/25/50.
- **Biomes:** `Arid`, `Temperate`, `Tundra` and `Arctic` add up to 100. Otherwise they're scaled proportionally too.
- **`Jungle` isn't part of that sum.** It's a separate value from 0 to 100, which is 50 in vanilla.
- Negative values or a zero sum are errors. In that case the vanilla percentages are kept and a warning is logged.

The example above shows the vanilla values, which are a good starting point.
