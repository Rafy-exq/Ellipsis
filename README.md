# Ellipsis – mod menu for Outlast 2

Ellipsis adds an in-game menu to Outlast 2. Categories include Player, Enemies, World, Challenges, Debug, Favorites, and Preferences. Preferences contains the appearance, sound, and key-binding settings.

AI-assisted code generation was used while writing and refining the mod.

## What you need

- Outlast 2 on Steam, up to date. Enemy spawning only works with this version. See [If enemies do not spawn](#if-enemies-do-not-spawn).
- Windows, 64-bit. You do not need to install anything else.

## Installing

1. Copy the `Ellipsis` folder into your Outlast 2 game folder, next to `Binaries` and `OLGame`. On a typical Steam installation this is `C:\Program Files (x86)\Steam\steamapps\common\Outlast 2`.
2. Start the mod with `Ellipsis/EllipsisLauncher.exe`.
3. Highly advised: Set up a key for the menu, as described in [Opening the menu](#opening-the-menu).

Note: Keep all supplied files together in the `Ellipsis` folder.

## Playing with EllipsisLauncher.exe

Always start the mod with `EllipsisLauncher.exe`. Starting Outlast 2 through Steam gives you the normal game without the mod.

Keep the launcher window open while you play. It closes by itself after you quit the game.

The launcher sets everything up for the game session and cleans up afterwards. Your game files stay unchanged:

- It temporarily adds Ellipsis to copies of the game's settings.
- It temporarily puts `dinput8.dll` next to the game. Ellipsis needs this file to spawn enemies.
- If you already have a `dinput8.dll` from another mod, it is set aside and put back when the game closes. That other mod does not run while you play Ellipsis.

If the launcher was closed too early or your PC crashed, start the launcher again. It finishes the cleanup by itself.

You can change options such as fullscreen, borderless mode, resolution, and skipping the startup videos in `LaunchConfig.ini`. Open it with any text editor.

## Opening the menu

You need a key that opens the menu. There are two ways to set one up.

**In the menu (recommended):**

1. Start the mod and open the console. By default, use the `Tilde` (`~`) or `Slash` (`/`) key.
2. Enter `ToggleMenu`.
3. Select **Preferences → Bind Command**.
4. Enter the name of your key, for example `F4`, and `ToggleMenu` as the command. Then save.

**In a settings file:** Open `OLGame/Config/DefaultInput.ini` in a text editor. Under `[OLGame.OLPlayerInput]`, in the keyboard-and-mouse bindings, add this line:

```ini
.Bindings=(Name="F4",Command="ToggleMenu")
```

You can choose another key instead of `F4`. That key hides and resumes the menu, and Escape closes it.

## Good to know

**Checkpoint jumps:** A jump to a checkpoint on another map takes a few seconds, because the game briefly loads its start map first. This is normal. Your active options, challenges, timer, and menu state come with you. Jumping to another checkpoint resets your gameplay progress.

**Respawning:** Your options stay active when you die or use `ReloadCP`. Third-person view comes back on its own. Free camera, fixed camera, and Ghost return to first person. On Insane, respawning resets your progress and returns to the main menu.

**Main menu:** If you go back to the main menu yourself, your session ends. After Continue, all options, challenges, and the timer start fresh. Your settings from Preferences and your saved positions are kept.

**Console commands:** See [here](Console-Commands.md) for the list of all commands, with descriptions and examples.

**Favorites:** You can right click on any function in the menu to add it to the favorites tab. Makes it easier to find commonly needed functions.

**Updating:** To update the Mod just replace your Ellipsis folder with the one from the newer version. Your mod settings might reset. Your key binds however should stay unchanged after the update.

**Removing:** Delete the `Ellipsis` folder. You can also delete `OLGame/Config/DefaultELConfig.ini`. Outlast 2 then runs as usual.

## If enemies do not spawn

If spawning fails, you will see a message containing `Enemy spawn failed`. Check the following:

- Did you start the game with `EllipsisLauncher.exe`?
- Is `dinput8.dll` in `Ellipsis/ModContent`?
- Are you using the Steam version? Ellipsis only supports the Steam version of the game, so a different build of OL 2 is not quite compatible.

Ellipsis does not create log files during normal play. If it cannot start this part of the mod, it writes a short `bridge.log` to `%LOCALAPPDATA%\Outlast2NativeBridge`. To open that folder, paste the path into the address bar of File Explorer. Please include that file when you report a problem.

## Known issues

The game can still crash in rare cases. If it happens to you, please let me know what you were doing.

## Manual setup without the launcher

This is only for people who prefer to start the game with their own `.bat` file. Most players should use the launcher. This method changes the game's settings permanently.

Keep the same `Ellipsis` folder layout and make these changes yourself:

1. Recommended: Back up `OLGame/Config/DefaultEngine.ini` and `DefaultInput.ini`.
2. Copy `Ellipsis/Config/DefaultELConfig.ini` to `OLGame/Config`.
3. Copy `Ellipsis/ModContent/dinput8.dll` to `Binaries/Win64`, next to `Outlast2.exe`. If a `dinput8.dll` is already there, it belongs to another mod. Rename it first, for example to `dinput8.dll.old`. Without this file Ellipsis still runs, but it cannot spawn enemies.
4. Open `OLGame/Config/DefaultEngine.ini` in a text editor. Add these lines to the sections that already exist, and leave everything else as it is:

   ```ini
   [Engine.ScriptPackages]
   +NativePackages=Ellipsis

   [Core.System]
   +SeekFreePCPaths=..\..\Ellipsis\ModContent
   ```

5. Set up the menu key as described in [Opening the menu](#opening-the-menu).
6. Create a `.bat` file e.g. `LaunchEllipsis.bat` directly in the game folder, next to `Binaries`, `OLGame`, and `Ellipsis`, containing:

   ```bat
   start .\Binaries\Win64\Outlast2.exe ?Game=Ellipsis.BMGame
   ```

Run this file to start the mod.

**When updating:** Copy the new `dinput8.dll` and `DefaultELConfig.ini` over the old ones. If the settings should be reset, delete `OLELConfig.ini`. It is in `OLGame/Config` or in `Documents\My Games\Outlast2\OLGame\Config`.

**When removing:** Delete `dinput8.dll` from `Binaries/Win64`, and rename your old `dinput8.dll` back if you had one. Then restore your backups of `DefaultEngine.ini` and `DefaultInput.ini`.

## Third-party software

Ellipsis uses MinHook. Its license is in `Outlast2Bridge-MinHook-LICENSE.txt`.

## Questions, suggestions, or feedback

Discord: rafy_exq

**Note:** I'm currently not actively working on the development of this mod. If you have feature requests or bug reports I will take note of them. But I won't promise to push out quick updates/fixes.