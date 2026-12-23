# Walk Around

![Walk Around](images/banner.png)

Get out of the truck in SnowRunner and walk around. You get out by the driver's door. There is no character model, only the view, and the driver isn't shown while you're out. Your game files are not changed.

![Getting out of a truck, walking around it and getting back in](images/walking.gif)

- Trucks, buildings and rocks are solid. Steep slopes can't be climbed, and deep water stops you.
- Stand by the cab of any truck you've unlocked to get in. Its name shows at the bottom of the screen.
- The truck you left stays where it is, with the handbrake on.

![Standing at a truck's cab, with its name at the bottom of the screen](images/get_in.png)

The gear shifter in the pictures is [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul), and the compass and inclinometer are from
[Overdue Maintenance](https://github.com/skoinks/overdue-maintenance).

## Keys

| What | Key |
|---|---|
| Get out, or get in by a cab | Numpad 9 |
| Go back to the truck you left | Hold Numpad 9 |
| Walk | The driving keys |
| Look around | Mouse |
| Sprint | Ctrl |
| Show the cursor | Hold Shift |

Numpad 9, Ctrl and Shift can be changed in MODS. Walk Around has no controller buttons.

## Requirements

- SnowRunner on PC. Tested on the Steam version.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has the switch and the keys.

To update, copy the new `scripts` folder over the old one.

To uninstall, delete `scripts\srmods\walk_around.srmod`. If you have no other Sideloader mods, delete `scripts\srloader.asi` too.

## Known limits

- Co-op is untested.
- You can't winch, repair or load cargo on foot.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.

Report problems in Issues and attach `Documents\My Games\SnowRunner\srloader.log`.

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.

See also [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance), [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul),
[Tank Tracks](https://github.com/skoinks/tank-tracks) and [Sideloader](https://github.com/skoinks/sideloader).
