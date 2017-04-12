## Goals

This project should produce a Windows executable that is usable by people with no programming knowledge. It will do the following:
- Recursively search text files in a given folder. All files ending in ".txt", ".text", or ".stam" will be concatenated together in memory. (DONE)
- Parse these files using a simple, proprietary syntax. (DONE)
- Provide human-readable error messages when unexpected syntax is discovered. (DONE)
- Interpret named scene descriptions, actions (with shortcut keys) and action results from the concatenated files. (DONE)
- Present these in a procedural format in the console, providing a retro text gaming experience. (DONE)
- Allow the user to choose actions for each scene. (DONE)
- Allow the user to backtrack or reset the game.
- Allow the user to save the game and resume it later.
- When the creator is satisfied with the adventure, allow them to package the concatenated game file into a single file for
distribution. This file will be Base64 encoded (but not encrypted), to add a slight layer of protection against players spoiling the ending. The file extension will be ".stam.game". (DONE)

## Roadmap for the future

- When testing a project, allow the user to jump to a scene by name.
- Allow the player to configure the `What do you do?` text on each scene.
- Variable storage, manipulation and response (so actions can have different results (or be unavailable) based on variable values, e.g. `You don't have enough mana!`).
- Dice roll to determine if an action succeeds or fails.
- Config file that determines things like the symbols used, default `What do you do?` text, and `[Press ENTER to continue.]` text. Maybe backtracking can be disallowed?
- Allow pictures to be displayed for each scene. http://stackoverflow.com/questions/33538527/display-a-image-in-a-console-application
- Go platform-agnostic.
