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
