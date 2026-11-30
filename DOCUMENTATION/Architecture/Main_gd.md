[Back](Architecture.md)

# Main.gd

`scripts/main.gd` is the script on the root scene, `scenes/main.tscn`. It extends `Node2D` and handles level transitions: it fades the screen, loads the next level in the background, replaces the current level, and restores the player.

## Node references

- `level_load_transition_rect`: `$LevelLoadTransition/ColorRect`, the overlay whose shader drives the fade.
- `pause_Menu`: `%pauseMenu`, the pause menu, looked up by unique name.
- `$Player`: the `Player` node, looked up by path inside the transition function.

The current level is found with the `level` group, so each level's root node must be in that group.

## _start_level_transition()

```gdscript
func _start_level_transition(
    target_level_path: String,
    density: String = "oak",
    pos: Vector2 = Vector2(0, -64),
    vel: Vector2 = Vector2(0, 0),
    jump_timer: float = 0.0,
    can_double_jump: bool = true,
    can_downward_dash: bool = true,
    dash_timer: float = 0.0,
    is_load: bool = false
) -> void:
```

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `target_level_path` | required | `res://` path of the level scene to load |
| `density` | `"oak"` | Material set on the player after the transition |
| `pos` | `(0, -64)` | Player's global position in the new level |
| `vel` | `(0, 0)` | Player's velocity in the new level |
| `jump_timer`, `can_double_jump`, `can_downward_dash`, `dash_timer` | `0.0`, `true`, `true`, `0.0` | Ability state restored on the player |
| `is_load` | `false` | `true` when restoring a save. Shortens the fade and sets the camera zoom. |

The function runs these steps in order:

1. Checks that the overlay has a `ShaderMaterial`. If not, it pushes an error and returns.
2. Sets the fade duration to 0.1 s when `is_load` is true and 2.4 s otherwise.
3. Sets the player's velocity to zero. If the camera has an `is_zoom` property, it sets `is_zoom` to false for a normal transition, or to true and disables the camera's process, centered on the origin, for a load.
4. Starts loading the target level in a background thread with `ResourceLoader.load_threaded_request()`.
5. Tweens the overlay's `shader_parameter/progress` to 1.0 and waits for the tween to finish.
6. Turns on frame skip, disables the player's physics process, disables the pause menu, and disables camera input.
7. Waits, one frame at a time, until the loaded status is `THREAD_LOAD_LOADED`.
8. Frees the node in the `level` group.
9. Instantiates the loaded level, adds it as a child, and moves it to index 0.
10. Sets the player's `global_position` to `pos` and its velocity to `vel`.
11. Tweens `progress` back to 0.0 over half the fade duration and waits for it.
12. Applies `density`, the jump and double-jump state, the stomp state, and the dash timer to the player.
13. Turns frame skip on again, re-enables the player's physics process, re-enables camera input and the pause menu, and restores the camera's zoom and process state.

## Notes

- Frame skip is set twice, once before the fade out and once after the new level is placed. See [Player](Player.md#frame-skip) for what it does.
- The player's physics is off while the screen is dark, so the player does not fall during the transition.
- The load runs in a background thread while the fade plays. The wait in step 7 only blocks the transition, not the rest of the game.
- The function has no handling for a failed load. If the status becomes `THREAD_LOAD_FAILED`, the loop in step 7 never exits.