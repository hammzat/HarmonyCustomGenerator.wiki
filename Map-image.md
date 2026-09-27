🇷🇺 [Русская версия](Превью-карты)

`Map Image` (`Превью Карты`)

```json
"Map Image": {
  "Enabled": true,
  "Scale (pixels per meter)": 0.75,
  "Ocean margin (pixels)": 350,
  "Draw grid": true,
  "Draw monument names": true
}
```

| Key | Default | Description |
|---|---|---|
| `Enabled` (`Включить`) | `true` | Render the preview to `mapimages/<map name>.png`. `false` skips it and saves about a minute per run |
| `Scale (pixels per meter)` | `0.75` | Image size: 0.75 on a 4000 map gives 3000 px plus the margins. From 0.1 to 4 |
| `Ocean margin (pixels)` | `350` | Ocean around the map on each side |
| `Draw grid` | `true` | The map grid, as in the game |
| `Draw monument names` | `true` | Monument names, custom monuments included |
