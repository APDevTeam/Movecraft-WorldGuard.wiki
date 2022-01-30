Movecraft-WorldGuard adds 5 new flags to WorldGuard:
* `allow-combat-release`
* `allow-craft-pilot`
* `allow-craft-rotate`
* `allow-craft-sink`
* `allow-craft-translate`

Per player, the following truth tables apply for the custom flags:
| `allow-craft-pilot` / `allow-craft-rotate` / `allow-craft-translate` | `build` | Result |
| --- | --- | --- |
| ALLOW | ALLOW | Allowed |
| ALLOW | DENY | Allowed |
| NONE | ALLOW | Allowed |
| NONE | DENY | Denied, normal message applies |
| DENY | ALLOW | Denied, custom flag denial message applies |
| DENY | DENY | Denied, custom flag denial message applies |

| `allow-craft-sink` | `pvp` | Result |
| --- | --- | --- |
| ALLOW | ALLOW | Allowed |
| ALLOW | DENY | Allowed |
| NONE | ALLOW | Allowed |
| NONE | DENY | Denied, normal message applies |
| DENY | ALLOW | Denied, custom flag denial message applies |
| DENY | DENY | Denied, custom flag denial message applies |

| `allow-combat-release` | `pvp` | `tnt` | Result |
| --- | --- | --- | --- |
| ALLOW | ALLOW | ALLOW | Combat release cancelled |
| ALLOW | ALLOW | DENY | Combat release cancelled |
| ALLOW | DENY | ALLOW | Combat release cancelled |
| ALLOW | DENY | DENY | Combat release cancelled |
| NONE | ALLOW | ALLOW | Combat release |
| NONE | ALLOW | NONE | Combat release |
| NONE | ALLOW | DENY | Combat release cancelled |
| NONE | NONE | ALLOW | Combat release |
| NONE | NONE | NONE | Combat release |
| NONE | NONE | DENY | Combat release cancelled |
| NONE | DENY | ALLOW | Combat release cancelled |
| NONE | DENY | NONE | Combat release cancelled |
| NONE | DENY | DENY | Combat release cancelled |
| DENY | ALLOW | ALLOW | Combat release |
| DENY | ALLOW | DENY | Combat release |
| DENY | DENY | ALLOW | Combat release |
| DENY | DENY | DENY | Combat release |