[Main Page](../My_First_Jump_And_Run.md)

# Launcher

`jumpandrunlauncher.cpp` is a small console program that starts the game from a release folder. It is not part of the SConstruct, so its build commands are on the [Building](../Building/Building.md) page.

## What it launches

Paths are relative to the current working directory, not to the launcher's own location.

| | Linux | Windows |
| :--- | :--- | :--- |
| Game executable | `bin/My_First_Jump_And_Run.x86_64` | `bin/My_First_Jump_And_Run.exe` |
| GDExtension library | `bin/libEXTENSION-NAME.linux.template_release.x86_64.so` | `bin/EXTENSION-NAME.windows.template_release.x86_64.dll` |

Both files must exist as regular files. If one is missing, the launcher prints `[ERROR] Target binaries missing:` followed by the expected path, waits for Enter, and exits with status 1.

## Startup

On Linux, `ensure_terminal()` returns immediately if stdout is already a terminal. Otherwise, it re-runs itself through a terminal emulator with `-e`. It tries, in order, the value of `$TERMINAL` if set, then `xterm`, `konsole`, `alacritty`, `kitty`, `foot`, `termite`, `urxvt`, `rxvt`, and `x-terminal-emulator`. The first one found on `PATH` replaces the process, and the relaunched launcher runs inside it.

If no terminal is found, the launcher tries `zenity` and then `kdialog` to show an error, prints the same message to stderr, and exits with status 1.

On Windows, `ensure_terminal()` allocates a console and redirects stdin, stdout, and stderr to it if the process has no console window.

Both platforms then check the two files, print their paths, and start the game.

## Launching the game

On Linux, the game is started with `posix_spawn` and the `POSIX_SPAWN_SETSID` flag, so it runs in its own session. It receives the launcher's command-line arguments.

On Windows, the game is started with `CreateProcessA`, using `bin` as the working directory. No command-line arguments are passed.

The launcher does not wait for the game to exit. It returns `0` as soon as the spawn succeeds. On Linux, the terminal it opened closes at that point, while the game keeps running.

## Notes

- Running the launcher from a folder other than the release folder fails with `Target binaries missing`, because the paths are relative.
- On Linux, the executable needs execute permission. See [Troubleshooting](../Troubleshooting/Troubleshooting.md#linux-permission-denied-when-launching).
- Development builds write the library to `bin/linux/` or `bin/windows/` (see [Building](../Building/Building.md)). The launcher looks directly in `bin/`, so the release `bin/` folder must contain the library. Exporting should place it there; check this after an export.
- The library name in the paths above is explained under [Troubleshooting](../Troubleshooting/Troubleshooting.md#library-name).