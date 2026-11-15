🇷🇺 [Русская версия](Превью-карты)

`Map Image` (`Превью Карты`)

```json
"Map Image": {
  "Enabled": true,
  "Scale (pixels per meter)": 0.75,
  "Ocean margin (pixels)": 350,
  "Draw grid": true,
  "Draw monument names": true,
  "Draw monument markers": true,
  "Draw rails": true,
  "Save a clean copy": false
}
```

| Key | Default | Description |
|---|---|---|
| `Enabled` (`Включить`) | `true` | Render the preview to `mapimages/<map name>.png`. `false` skips it and saves about a minute per run |
| `Scale (pixels per meter)` | `0.75` | Image size: 0.75 on a 4000 map gives 3000 px plus the margins. From 0.1 to 4 |
| `Ocean margin (pixels)` | `350` | Ocean around the map on each side |
| `Draw grid` | `true` | The map grid, as in the game |
| `Draw monument names` | `true` | Monument names, custom monuments included. With a white outline, so they read on water and snow |
| `Draw monument markers` | `true` | A dot under each name, colored by kind: safe zone green, custom monument purple, small and roadside light, the rest orange |
| `Draw rails` | `true` | Surface rails as a dark line with sleepers |
| `Save a clean copy` | `false` | Also save `mapimages/<map name>.clean.png`: the map without names, markers, rails, grid and caption. Handy for drawing your own on top |
