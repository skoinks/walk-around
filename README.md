# Walk Around

![Walk Around](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

**Walk Around is now part of [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance), from version 1.28 on. There are no more
updates here.** Your settings are kept when you install it over this one. The other mods in the pack can each be switched off in MODS.

Get out of the truck in SnowRunner and walk around. You get out by the driver's door. There is no character model, only the view, and the driver isn't shown while you're out. Your game files are not changed.

![Getting out of a truck, walking around it and getting back in](images/walking.gif)

- Trucks, buildings and rocks are solid. Steep slopes can't be climbed, and deep water stops you.
- Stand by the cab of any truck you've unlocked to get in. Its name shows at the bottom of the screen.
- The truck you left stays where it is, with the handbrake on.

![Standing at a truck's cab, with its name at the bottom of the screen](images/get_in.png)

The gear shifter in the pictures is [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul), and the compass and inclinometer are from
[Overdue Maintenance](https://github.com/skoinks/overdue-maintenance).

## Keys

| What | Keyboard and mouse | Controller |
|---|---|---|
| Get out | Numpad 9 | D-pad left + left stick press |
| Get in by a cab | Numpad 9 | Y |
| Go back to the truck you left | Hold Numpad 9 | Hold Y |
| Walk | The driving keys | Left stick |
| Look around | Mouse | Right stick |
| Sprint | Hold Ctrl | Left stick press, until you stand still |
| Show the cursor | Hold Shift | none |

All but the driving keys, the mouse and the sticks can be changed in MODS. On foot, the other controller buttons do nothing but open the map
and the pause menu, so a button can do one thing there and another while you drive. Looking around uses the game's sensitivity and
inverted settings for the controller.

On a PlayStation controller, D-pad left is the game's engine button, so getting out has no button at first. Choose one in MODS.

## Requirements

- SnowRunner on PC, Steam or Epic. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has the switch and the keys.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

To uninstall, delete `scripts\srmods\walk_around.srmod` and `scripts\walk_around.asi`. If you have no other Sideloader mods, delete `scripts\srloader.asi` too.

## Known limits

- Co-op is untested.
- You can't winch, repair or load cargo on foot.

## Languages

The mod follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.

Report problems in Issues and attach `Documents\My Games\SnowRunner\srloader.log`.

## My other mods

- [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance): QoL and bugfix pack for SnowRunner
- [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul): real gear shifters
- [Gauges Overhaul](https://github.com/skoinks/exterior-gauges): the truck's own dials in the outside view
- [Weather Effects Overhaul](https://github.com/skoinks/weather-effects-overhaul): working wipers, and weather that changes by itself
- [Immersive Minimap and GPS](https://github.com/skoinks/immersive-minimap-and-gps): a minimap in the corner and a GPS on the dash
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.
