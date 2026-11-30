[Back](Architecture.md)

# Save system

The save system stores one save slot as JSON. `scripts/save_manager.gd` is an autoload named `save_manager`, so it is available in every scene. The pause menu's Save and Load buttons call it (`assets/menus/pause/scripts/pause_menu.gd`).

## File location

| Build | Path |
| :--- | :--- |
| Editor | `res://save/save1.json` (the `save/` folder in the project root) |
| Exported | `save/save1.json` two folders above the executable, next to `bin/` |

`get_save_dir()` picks the path based on `OS.has_feature("editor")`. The `save/` folder is listed in `.gitignore`.

## File format

```json
{
	"level": "res://scenes/level_2.tscn",
	"density": "oak",
	"position": { "x": 0.0, "y": 0.0 },
	"velocity": { "x": 0.0, "y": 0.0 },
	"jump_timer": 0.0,
	"can_double_jump": true,
	"can_downward_dash": true,
	"dash_timer": 0.0
}
```

| Field | Type | Source |
| :--- | :--- | :--- |
| `level` | String | `scene_file_path` of the node in the `level` group |
| `density` | String | `get_character_material()` on the player |
| `position` | Vector2 | `player.global_position` |
| `velocity` | Vector2 | `player.velocity` |
| `jump_timer` | float | `get_jump_timer()` |
| `can_double_jump` | bool | `get_can_double_jump()` |
| `can_downward_dash` | bool | `get_can_downward_dash()` |
| `dash_timer` | float | `get_dash_timer()` |

The slot name is hard-coded as `save1`. There is only one slot.

## Saving

`save_game()` takes the eight values above, writes them as tab-indented JSON, and returns `true` on success. It creates the `save/` folder if it does not exist. It returns `false` and calls `push_error()` if the file cannot be opened or written. On success it waits one frame before returning.

The pause menu's `_on_save_pressed()` reads the values from the player and the level, calls `save_game()`, and then disables the UI.

## Loading

`load_game()` runs these steps:

1. Returns silently if `save1.json` does not exist.
2. Parses the file. Returns silently if the parse result is `null`.
3. Reads each field into a local variable.
4. Calls `_start_level_transition()` on `get_tree().current_scene` with `is_load = true`.

The transition is the same one described in [Main.gd](Main_gd.md). `is_load = true` shortens the fade and sets the camera zoom.

The current scene must be the main scene, since that is the node that owns `_start_level_transition()`.

## Notes

- `load_game()` does not check each key. A missing or mistyped key causes a runtime error when the data is read.
- The file is not checked after `FileAccess.open()` for `load_game()`. If the file cannot be opened, the call to `get_as_text()` fails.
- `level` is loaded as a scene path, so the level scene must still exist at that path when the save is loaded.
- `DEFAULT_SAVE_NAME` is declared in the script but not used. The file name comes from the literal `"save" + "1" + SAVE_TYPE`.

## See also

- [Architecture](Architecture.md)
- [Main.gd](Main_gd.md)
- [Player](Player.md)
- [Troubleshooting](../Troubleshooting/Troubleshooting.md#save-file-not-found-or-not-loading)