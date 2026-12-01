% Inventory and Crafting - NZ:P Mapping Documentation
# Inventory and Crafting

## Introduction

_Nazi Zombies: Portable_ offers a robust inventory management and crafting system meant to imitate _Call of Duty: Black Ops II_, controlled via map triggers and a part registry defined in `data/inventory/<mapname>.json`.

## Power Switch Example

```json
{
  "groups": {
    "switch_parts": { "capacity": 1, "swap": true }
  },
  "parts": {
    "handle": { "group": "switch_parts", "name": "Handle", "model": "models/machines/hl_scale/power_handle.mdl" },
    "case": { "group": "switch_parts", "name": "Case", "model": "models/machines/hl_scale/power_switch.mdl" },
    "zombie_arm": { "group": "switch_parts", "name": "Zombie Arm", "model": "models/props/severed_arm.mdl" }
  },
  "recipes": {
    "switch": {
      "name": "Power Switch",
      "parts": ["handle", "case", "zombie_arm"],
      "target": "switch_built"
    }
  },
  "entries": [{
    "category": "Recipes",
    "name": "Power Switch",
    "cells": [
      { "part": "handle", "icon": "gfx/<mapname>/inventory/handle" },
      { "part": "case", "icon": "gfx/<mapname>/inventory/case" },
      { "part": "zombie_arm", "icon": "gfx/<mapname>/inventory/zombie_arm" }
    ]
  }]
}
```

### Part Pickups

Place a `trigger_interact` brush and a `target_inventory` point entity for each part.

| Part | `trigger_interact` target | `target_inventory` targetname | `target_inventory` inventory_key |
|---|---|---|---|
| Handle | `take_handle` | `take_handle` | `handle` |
| Case | `take_case` | `take_case` | `case` |
| Zombie arm | `take_arm` | `take_arm` | `zombie_arm` |

### Assembly

Set the `trigger_craft` brush's `inventory_key` to `switch`. The recipe fires `switch_built` once all three parts are installed.

## Inventory Fields

| Group Field | Default Value | Description |
|---|---|---|
| `capacity` | `0` | Maximum parts held per player, or per team for a shared group. Zero removes the limit. |
| `swap` | `false` | If enabled, picking up a part at capacity drops the oldest part. |
| `shared` | `false` | If enabled, any player can install parts collected by the team. |
| `solo` | Omitted | Replaces the group settings in single-player. |
| `return_on_death` | `true` | On death or disconnect, return personal parts to the point entity that granted them. Set to `false` to drop them at the player when there is safe ground. |

The part's `model` is used for dropped pickups. Set `sound` to play a sound on pickup. If a part has a `return_target`, the game fires that target in place of spawning a pickup at the grant point.

## Crafting Fields

| Recipe Field | Default Value | Description |
|---|---|---|
| `duration` | `3` | Crafting time in seconds. |
| `require_all` | `false` | Install all remaining parts together. |
| `pool` | Omitted | Name to use as `inventory_key` on a brush that accepts several recipes. |
| `contribution_target` | Omitted | Target fired after each contribution. On a part, this field fires when that part is installed. |
| `target` | Omitted | Target fired on completion. The brush also fires its own targets. |

The first brush to receive a part becomes the build location for that recipe. If more than one recipe is available at a brush, tap Use to cycle recipes. Spawnflag `1` lets the brush accept another recipe after completion.

To reset a build and return its installed parts, fire a `target_inventory` with `inventory_action` set to `reset` and `inventory_key` set to the recipe ID.

## Scoreboard

Icon paths are relative to `nzp/` and omit the file extension. Substitute the BSP name for `<mapname>` in the example paths.

- Use `installed_icon` to change a part's image when installed. A cell with `recipe` tracks the whole build.
- Set `team_popup` on an entry to show its pickup popup to all players. Set `popup` to `false` to disable it.
- Set `pin_carried` on a cell to show the part on its carrier's HUD.
- Use `overlay` to draw a transparent image over another cell in the same `slot`.

For icons that change during a quest, give the cells the same `slot` and `phase`, with a different `value` for each cell. Set the starting value in the JSON's `phases` object. To change it, fire a `target_inventory` with `inventory_action` set to `phase`, the phase name in `inventory_key`, and the new value in `inventory_value`.