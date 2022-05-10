## [DebugToolkit](https://thunderstore.io/package/IHarbHD/DebugToolkit/)
- this mod adds many useful commands to the RoR2 console for testing and debugging purposes
  - the console can be opened using `ctrl + alt + ~`
  - once you open the console once, you should only have to press `~` to open and close it again
- the list of available commands can be found on the mod's [Thunderstore page](https://thunderstore.io/package/IHarbHD/DebugToolkit/)

### Macros
- the normal user won't need any of the commands available, but I have mapped two macros by default that might be useful
- **F1:** `god` + `noclip`
  - `god`: you can't take damage
  - `noclip`: you can fly and pass through objects; sprinting doubles the speed
  - **Note:** changing stages (e.g. using a teleporter, using the `next_stage` command, etc.) will automatically disable `noclip` but NOT `god`. This causes the commands to be desynced, and using **F1** will only toggle them back and forth. To fix this, simply open the console as explained above and enter the command `god` again. This will toggle it back off, and allow **F1** to work properly again.
- **F2:** `kill_all` + `no_enemies`
  - `kill_all`: kills all members of a specified team (defaults to monster team)
  - `no_enemies`: toggles enemy spawning
  - **Note:** `no_enemies` state carries over between runs, so remember to toggle enemies back on

### Other Useful Commands
- `respawn`: respawns you at the map spawnpoint
- `midgame`, `lategame`: presets for testing; spawns you in the Bazaar with a set of random items

## FAQ
Q: "Hey blazing, aren't all of these commands considered "cheating"?

A: Outside of a testing environment, yes.

Q: "Then why did you tell us about them?"

A: Primarily to reduce frustration when bugs happen. Get stuck under the map? **F1**. I also just don't feel like hiding them stops anyone from "cheating" who would anyways. I'm not your boss, so decide for yourself what makes the game fun and what you'll allow.
