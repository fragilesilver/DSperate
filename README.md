# DSperate for muOS (Andromeda and Supernova)

This fork packages [DSperate](https://github.com/beebono/DSperate), beebono's
Nintendo DS and DSi emulator, as a one-file installer for
[muOS](https://muos.dev) on the Anbernic RG35XX family (Allwinner H700).

The emulator is upstream's own code and its own prebuilt binaries. This fork
adds only the muOS side: a launcher, a starting config and a core definition,
so that DSperate shows up as a standalone emulator for the Nintendo DS system.

Upstream's README, with the full feature list, is in
[README.upstream.md](README.upstream.md).

## Status

| DSperate | muOS | Package | On device |
|---|---|---|---|
| **v4.6.0** | 2606.0 Andromeda | `dsperate-v4.6.0-andromeda.muxzip` | awaiting device test |
| **v4.6.0** | 2612 Supernova | `dsperate-v4.6.0-supernova.muxzip` | awaiting device test |
| v4.4.2 | 2606.0 Andromeda | `dsperate-v4.4.2-andromeda.muxzip` | ✔ passed (RG35XX Pro) |
| v4.4.2 | 2612 Supernova | `dsperate-v4.4.2-supernova.muxzip` | ✔ passed (RG35XX Pro) |
| v4.2.0 | 2606.0 Andromeda | `dsperate-v4.2.0-andromeda.muxzip` | ✔ passed (RG35XX Pro) |
| v4.2.0 | 2612 Supernova | `dsperate-v4.2.0-supernova.muxzip` | ✔ passed (RG35XX Pro) |
| v4.0.1 | 2606.0 Andromeda | `dsperate-v4.0.1-andromeda.muxzip` | ✔ passed (RG35XX Pro) |
| v4.0.1 | 2612 Supernova | `dsperate-v4.0.1-supernova.muxzip` | ✔ passed (RG35XX Pro) |

v4.6.0 is a pre-release until it passes the same checks on the device, plus
clean sound (DSperate now writes to ALSA directly), and the RetroAchievements
sign-in described below.

Each earlier package was tested on an RG35XX Pro (v4.0.1 on 2026-11-24, v4.2.0 on
2026-12-02, v4.4.2 on 2026-12-10) and passed all of these checks:
- a DS game boots;
- an in-game save survives a reboot;
- an existing save from an older version still loads;
- saving and loading a state works;
- a DSi game runs at an acceptable speed;
- (v4.2.0 and later) a melonDS DS save is shared with DSperate and back;
- (v4.4.2) the menu keyboard works, and the DSi Menu comes back normally after sleep.

Other RG35XX models (Plus, H, SP, 2024) use the same H700 SoC and should behave
the same, but only the Pro has been tested. Handhelds with other chips are not
covered.

## Which package

- **`-andromeda`**: muOS 2606.0 Andromeda (final release). Builds of Andromeda older
  than October 2026 used a different core-list layout and are not supported.
- **`-supernova`**: muOS 2612 Supernova.

The two are not interchangeable. Each muOS release keeps its core definitions in
a different place and format.

## Install

1. Download the package for your muOS release from
   [Releases](https://github.com/fragilesilver/DSperate/releases).
2. Copy the `.muxzip` to `ARCHIVE/` on SD1.
3. On the device, open **Applications → Archive Manager** and install it.
4. **Reboot.** muOS reads core definitions at boot.
5. In the Nintendo DS ROM folder, set the core to **DSperate - Standalone**
   (for one game, or for the whole folder).

Reinstalling or updating never overwrites your settings. The config is created
from the packaged defaults on the first launch only.

## What it installs

| Package section | Lands at | Contents |
|---|---|---|
| `emulator/` | `/opt/muos/share/emulator/dsperate/` | `dsperate`, `dsperate-headless`, `dsperate.ini.default` |
| `script/` | `/opt/muos/script/launch/ext-dsperate.sh` | launcher |
| `info/` | `SD1/MUOS/info/manifest/` | DS core definition: `core.json` (Andromeda) or `core/Nintendo/Nintendo DS.json` (Supernova) |

## Files on the device

| What | Where |
|---|---|
| Config | `/opt/muos/share/emulator/dsperate/.config/dsperate/dsperate.ini` |
| Battery saves | `MUOS/save/file/DSperate/` |
| Save states | `MUOS/save/state/DSperate/` |
| Screenshots | `MUOS/screenshot/` |
| BIOS, firmware, cheats (optional) | `MUOS/bios/nds/` (`bios9.bin`, `bios7.bin`, `firmware.bin`, `usrcheat.dat`) |
| Last run's log | `SD1/MUOS/log/dsperate.txt` |
| Last run's save sharing | `SD1/MUOS/log/dsperate-sync.txt` |

The `MUOS/...` paths are on SD1. Games run without BIOS or firmware dumps.
A set dumped from your own DS adds the firmware boot screen and cycle-exact BIOS
timing. DSi mode needs dumps from your own DSi. None are included.

## Sharing saves with RetroArch (melonDS DS, melonDS)

DSperate (4.1.0 and later) can use RetroArch's `.srm` saves, but only looks in
its own save folder and beside the ROM. muOS's RetroArch keeps each core's saves
in its own folder, so the launcher bridges the two:

- **Before a game**, if `MUOS/save/file/melonDS DS/<game>.srm` (or
  `MUOS/save/file/melonDS/<game>.srm`) is newer than DSperate's copy, it is copied
  into `MUOS/save/file/DSperate/`.
- **After the game**, if DSperate wrote that `.srm`, it is copied back to the
  RetroArch folder.
- Whatever a copy replaces is kept beside it as `<game>.srm.bak`.
- Nothing happens for games that have no RetroArch save.

When a game has both a `.sav` and a `.srm`, DSperate asks which to use before
the game starts, with the newest one selected. Pick **RETROARCH** to keep playing
the RetroArch save; it then goes back to RetroArch after each session. Pick
**RAW** to keep DSperate's own `.sav`, and RetroArch's save is left untouched.
Each choice can be remembered per game ("Don't ask again"), or fixed for every
game with `[emu] save_file = srm` in `dsperate.ini`.

The two emulators share in-game (battery) saves only. Save states are not
compatible between them.

## RetroAchievements

RetroAchievements are off in DSperate by default, and while they are off the
pause menu has no RETROACHIEVEMENTS page. To turn them on, set this in
`dsperate.ini` (the `.config` folder is hidden in most file managers):

```ini
[cheevos]
enabled = true
```

**Sign in once in RetroArch, not in DSperate.** DSperate's own sign-in does not
last: up to v4.6.0 it never saves the login token, so every launch starts signed
out. From the v4.6.0 package on, the launcher points DSperate at muOS's RetroArch
config instead (`/opt/muos/share/info/config/retroarch.cfg`). If you have signed
in under RetroArch's **Settings → Achievements**, DSperate picks up that login
(`cheevos_username` and `cheevos_token` only, never the password) at every launch.

## Notes

- **Video goes straight to the framebuffer** (`[video] sink = fbdev`). This skips
  the SDL2 that muOS ships for its own frontend.
- **Sound goes straight to ALSA** (DSperate 4.6.0 and later, with the starting
  config's `[audio] driver = alsa`). If sound crackles or stops, setting
  `DS_AUDIO_SDL=1` in the launcher brings back SDL's audio device.
- **Face buttons.** muOS's default *Retro* control scheme already lays the
  buttons out Nintendo-style, so the starting config maps the face buttons
  one-to-one. If you switch the content's control scheme to *Modern*, remove the
  `[pad]` block from `dsperate.ini` to get DSperate's own defaults back.
- **After a muOS update, install the package again.** The core definition on
  SD1 replaces muOS's own (the DS system's on Supernova, the whole core list on
  Andromeda). A stale copy can hide cores that a muOS update adds.
- **Supernova's "Refresh Core Definitions" task removes DSperate.** It moves
  every core definition on SD1, this package's included, into
  `MUOS/info/manifest-backup/`. After running it, install the package again
  to bring DSperate back.
- **DSi games** use DSperate's exact timing model by default. Setting
  `[emu] timing` in `dsperate.ini` picks another model; DSperate then shows a
  notice at launch.
- **A battery save that can't be read stops the launch** (new in DSperate
  4.0), so a damaged save isn't silently replaced. Check the log above.

## Uninstall

Delete `/opt/muos/share/emulator/dsperate/` and
`/opt/muos/script/launch/ext-dsperate.sh`. Then delete the DS core definition
this package added under `SD1/MUOS/info/manifest/` (on Andromeda, the whole
`core.json` there) and reboot. Your saves in `MUOS/save/` are left alone.

## Credits and licence

DSperate is by beebono and contributors. This fork follows upstream
releases and does not change the emulator itself. Report emulator bugs
[upstream](https://github.com/beebono/DSperate/issues), and muOS packaging
problems here. muOS is by the [MustardOS](https://github.com/MustardOS) team.
This fork is not affiliated with either project.

GPL-3.0, as upstream; see [LICENSE](LICENSE).
