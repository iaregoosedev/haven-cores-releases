# haven-cores-releases

Downloads for the [Haven](https://github.com/iaregoosedev/haven) Android launcher:

- **Emulator cores**, which Haven downloads the first time a game needs one. Layout:
  `<core>/<version>/<abi>.zip`, each zip holding one `haven_<core>_libretro_android.so`.
- **Haven itself**, in `haven/`: the newest APK and `latest.json`, which Haven checks to offer
  in-app updates. Android only installs an update signed with the same key as the Haven you have.

| Core | What it is | Licence |
| --- | --- | --- |
| `gba` | Game Boy Advance; games can also be joined by a link cable (older Haven versions also used it for Game Boy and Game Boy Color). Built from [mgba-splitscreen](https://github.com/Spuds0588/mgba-splitscreen) (commit a8cb708), on [mGBA](https://mgba.io), with Haven's changes. | MPL-2.0 |
| `ds` | Nintendo DS. Built from [melonDS DS](https://github.com/JesseTG/melonds-ds) 1.4.0, on [melonDS](https://melonds.kuribo64.net), with a small build fix and melonDS's OpenGL renderer ported to OpenGL ES 3.0 (release 2 and later) for higher internal resolutions, texture filtering and smooth 2D for it (release 4 and later), and closing the gaps between polygons with sharp and xBR texture filtering (release 6 and later; release 7 keeps decals such as flowers when closing gaps, release 8 keeps closed gaps clean with better polygon splitting on, and release 9 fills only the holes so buildings stay steady, with sharp text under smooth 2D; release 10 hardens the Windows fault handler). | GPL-3.0 |
| `gb` | Game Boy and Game Boy Color. Built from [SameBoy](https://github.com/LIJI32/SameBoy) v1.0.5 by Lior Halphon, with Haven's changes. | MIT (Expat) |
| `nes` | NES and Famicom (Famicom Disk System with the player's own BIOS). Built from [FCEUmm](https://github.com/libretro/libretro-fceumm) (commit fb919fb), unchanged. | GPL-2.0-or-later |
| `snes` | Super Nintendo and Super Famicom. Release 2 and later: built from [Snes9x](https://www.snes9x.com) 1.63 through its libretro port ([libretro/snes9x](https://github.com/libretro/snes9x), commit f79edac), unchanged. Release 1 was [bsnes](https://github.com/bsnes-emu/bsnes) v115 (GPL-3.0) with small Haven changes. | Snes9x licence (non-commercial); release 1 GPL-3.0 |
| `psp` | PlayStation Portable. Built from [PPSSPP](https://github.com/hrydgard/ppsspp) v1.20.4, unchanged; each zip also carries PPSSPP's run-time assets (fonts, VFPU tables). | GPL-2.0-or-later |
| `wii` | Wii and GameCube. Built from Dolphin's libretro core ([libretro/dolphin](https://github.com/libretro/dolphin), December 2026, on [Dolphin](https://dolphin-emu.org) 2609b). Release 1 is unchanged; release 2 adds DolphinBar support, release 3 opens the Wii Menu (importing the player's own BootMii NAND backup) and the GameCube's start-up screen from the player's own IPL, and release 4 saves on the emulation thread (so leaving a game doesn't freeze), keeps each thread's signal stack its own, and changes resolution mid-game (Haven's patches in haven-cores `wii/patches`). Each zip also carries Dolphin's `Data/Sys` files (game fixes, fonts) under `system/dolphin-emu/Sys`. arm64-v8a and x86_64 only. | GPL-2.0-or-later |
| `psx` | PlayStation. Built from [PCSX ReARMed](https://github.com/libretro/pcsx_rearmed) r26 (commit 7392607), with a small Haven change so it can start with no disc and open the console's own menu from the player's own BIOS (Haven never supplies a BIOS). | GPL-2.0 |
| `switch` | Nintendo Switch homebrew and games, with the player's own keys and firmware (Haven never supplies keys, firmware or games). Built from [Eden](https://git.eden-emu.dev/eden-emu/eden) v0.2.1, unchanged. Not a libretro core: Haven's Switch player runs it directly; the zip keeps the same file name. arm64-v8a zips also carry Eden's GPU driver hook libraries. | GPL-3.0-or-later |
| `wiiu` | Wii U, on Windows and Android arm64 (Vulkan only on Android; recent Snapdragon phones). Built from [cemu-libretro](https://github.com/WizzardSK/cemu-libretro) (commit 290dd22), the libretro port of [Cemu](https://cemu.info); release 4 stops its idle threads spinning on phones and changes resolution (½× to 1×) mid-game (Haven's changes in haven-cores `wiiu`). Each zip also carries Cemu's `gameProfiles` (per-game settings) under `system/Cemu`; it does not carry keys, system fonts or any Wii U system files, which the player supplies. No save states. | MPL-2.0 |

## Source

These are built from Haven's haven-cores repo. Each core is its upstream project's source plus a
few small changes, described in that core's `HAVEN.md`. The upstream source is at the links above.
For the exact source of any build here, including Haven's changes, open an issue on this repo and
it will be provided under the core's licence. The same goes for the Haven APK, whose built-in player
is GPL-3.0.
