🇷🇺 [Русская версия](Требования-к-карте)

`Map Requirements` (`Требования к Карте`)

Like the "must have" filters on map sites: say which monuments the map needs, and the launcher keeps generating until it gets one.

```json
"Map Requirements": {
  "Enabled": true,
  "Monuments": { "launch_site": 1, "harbor": 2, "Cobalt Bunker": 1 },
  "OnMissing": "Reroll",
  "MaxAttempts": 10
}
```

| Key | Default | Description |
|---|---|---|
| `Enabled` (`Включить`) | `false` | Check the map against the list at the end of every run |
| `Monuments` | `{}` | `"part of name": N`: the map needs at least N such monuments. Prefab names like `launch_site`, `harbor`, `airfield_1`, or a [custom monument](Custom-monuments)'s `Name`. A part of the name counts every match, case doesn't matter: `harbor` counts `harbor_1` and `harbor_2` together |
| `OnMissing` | `Reroll` | `Reroll`: generate again with a random seed until the map has everything (**only with the launcher**). `Warn`: keep the map and list what's missing |
| `MaxAttempts` | `10` | Attempts in total, the first one included. After the last one the map is kept as it is |

**How a reroll looks:**
- The rejected map is deleted; its report stays, marked as rejected, so you can see what was missing.
- The launcher starts the next attempt with a random seed. The Generate tab shows `attempt 2`, `attempt 3`…
- The map that passes is saved as usual. The report and the [Maps tab](First-run-and-generation#maps-tab) show `requirements met` or what's missing.

> The editor suggests monument names as you type: it learns them from your previous runs.

> Without the launcher (server started by hand) `Reroll` works like `Warn`: the server can't restart itself with another seed.
