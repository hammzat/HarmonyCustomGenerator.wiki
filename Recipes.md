🇷🇺 [Русская версия](Готовые-рецепты)

**Small map with ring road and ring rail, no rivers**
```json
"Road": { "ShouldChange": true, "Enabled": true, "GenerateRing": true, "GenerateSideMonuments": true, "GenerateSideObjects": true },
"Rail": { "ShouldChange": true, "Enabled": true, "GenerateRing": true, "GenerateSideMonuments": true, "GenerateSideObjects": false },
"Remove Rivers": true
```

**More snow, less desert**
```json
"Change percentages": true,
"Biome Percentages (Arid+Temperate+Tundra+Arctic = 100, Jungle is separate)": { "Arid": 15, "Temperate": 25, "Tundra": 20, "Arctic": 40, "Jungle": 30 }
```

**5 harbors, no ferry terminal** (group `monument/harbor`)
```json
"ShouldChange": true, "Generate": true, "TargetCount": 5, "MinDistanceSameType": 300,
"IncludePrefabs": ["harbor"], "PrefabCopies": { "harbor": 5 }, "IgnoreWorldSizeMultiplier": true
```

**One fishing village of a specific type** (group `monument/fishing_village`)
```json
"ShouldChange": true, "Generate": true, "TargetCount": 1, "IncludePrefabs": ["fishing_village_c"]
```

**No lighthouses** (group `monument/lighthouse`)
```json
"ShouldChange": true, "Generate": false
```

**No underground railway and no powerlines**
```json
"Remove underground tunnels (also removes entrances)": true,
"Remove large powerlines": true
```

**Bigger landmass, wide beaches** (`Main Generator`, `Land shape`)
```json
"Land shape": { "Land level (m)": 12, "Flat beaches (m)": 8, "Fill inland sea": true }
```

**Archipelago: many small islands**
```json
"Land shape": { "Land level (m)": -10, "Mountain height (1 = default)": 0.8, "Flat beaches (m)": 5, "Shallow shelf (m)": 12 }
```

**A volcano in the middle of the island**
```json
"Land shape": { "Volcano height (m, 0 = none)": 220, "Volcano radius (m)": 500 }
```

**6 oil rigs** (group `monument/offshore`)
```json
"ShouldChange": true, "Generate": true, "TargetCount": 6, "IgnoreWorldSizeMultiplier": true,
"PrefabCopies": { "oilrig_1": 3, "oilrig_2": 3 }
```

**More rivers, more icebergs and ore**
```json
"Max rivers (0 = vanilla)": 5,
"Min distance between rivers (m)": 300,
"Decor density (part of folder: multiplier)": { "decor/iceberg": 3, "resource/ores": 2 }
```

**Barren map: no grass, no decor rocks**
```json
"Remove grass": true,
"Blocked prefabs": ["autospawn/decor/"]
```

**Only maps with a Launch Site and 2 harbors** ([Map requirements](Map-requirements))
```json
"Map Requirements": { "Enabled": true, "Monuments": { "launch_site": 1, "harbor": 2 }, "OnMissing": "Reroll", "MaxAttempts": 10 }
```

> Most of these are also one-click presets in the editor: **✦ Presets** at the top.
