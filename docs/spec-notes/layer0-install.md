# Spec note: Layer 0 — the user's install and the original executable

Ground truth comes from the user's own Steam copy at
`F:\SteamLibrary\steamapps\common\Fallout New Vegas` (inventory of 465 files, 9.9 GB,
kept privately as `install-inventory.json`; hashes of the staged files in
`staged-inventory.json`). Tags as in the other notes.

## Game build

- `FalloutNV.exe` version resource: FileVersion/ProductVersion **1.4.0.525**, PE
  timestamp 2011-07-01 [observed]. This is the final patch level; all goldens are for
  this build.
- Content present: base game, Dead Money, Honest Hearts, Old World Blues, Lonesome Road,
  Gun Runners' Arsenal, and the Caravan/Classic/Mercenary/Tribal packs [observed].

## Executable protection (constraint)

- The EXE has a `.bind` section and its `.text` section has Shannon entropy 8.000
  bits/byte (encrypted/compressed), consistent with a Steam DRM wrapper [observed].
- Per spec section 2 (no DRM circumvention) the code section is **not** unpacked or
  disassembled. Behavioural ground truth will come from public documentation, data
  observation, and runtime capture through the script-extender ecosystem (xNVSE) on the
  running game. Only unencrypted data (imports, `.rdata` strings, resources) was read.

## Third-party components (identify → replace with open equivalents)

Evidence from the import table and unencrypted strings [observed]:

| Component | Evidence | Open replacement direction |
|---|---|---|
| Direct3D 9 + D3DX 9 (d3dx9_38) | imports `d3d9.dll`, `d3dx9_38.dll` (shader assembly/compilation) | Vulkan/OpenGL via an abstraction; shaders rewritten |
| Havok physics | RTTI `hk*` classes, `Havok libs built with version`, `HavokStream.cpp` path | Open physics engine (e.g. Bullet/Jolt) driven by NIF `bhk*` collision data |
| SpeedTree RT | `CSpeedTreeRT::*` strings, `BSTreeManager.cpp` | Custom tree renderer from TREE/SPT data (only 3 TREE records in FalloutNV.esm) |
| FaceGen SDK | `SDK\FaceGen\algs.cpp`, `BSFaceGen*` classes, `.egm/.egt/.tri` patterns | Original morph implementation from documented EGM/EGT/TRI formats |
| Bink video | imports `binkw32.dll` (`_BinkOpen@8` …), `Data\Video\FNVIntro.bik` | An open Bink decoder (e.g. FFmpeg's) or skip intro videos |
| Ogg Vorbis | imports `libvorbisfile.dll` (`ov_open_callbacks` …) | libvorbis (already open) |
| Audio output | imports `DSOUND.dll`, `WINMM.dll`; no FMOD/Wwise strings; two Miles-related strings (`Enumerates Miles samples and streams`, `DebugMilesPS3`, near file offset 0xC408AB) but no Miles DLL import [observed] — likely leftover debug/console code [hypothesis] | OpenAL Soft / miniaudio |
| Input | `DINPUT8.dll`, `XINPUT1_3.dll` | SDL |
| Steam | `steam_api.dll` | Not needed |
| Networking | `WSOCK32.dll` (21 ordinal imports) | purpose unknown [hypothesis: debug/remote tools]; not needed |

**UI is not Flash.** The spec's hypothesis of a Flash/Scaleform UI is not supported:
there are no Scaleform/GFx strings, and the EXE references XML menu definitions
(`Data\Menus\Main\hud_main_menu.xml`, `inventory_menu.xml`, `dialog_menu.xml`,
`Data\Menus\CharGen\*.xml`) which ship in `Fallout - Misc.bsa` under `menus\` [observed].
The UI layer must reimplement Bethesda's XML menu system (tile/layout definitions +
DDS textures + fonts).

Other observations:
- Shader packages: `Data\Shaders\*.sdp` (16 files) [observed]; precompiled D3D9 shaders,
  to be replaced, not ported.
- `Fallout_default.ini` `[Archive]` lists the base archives (see `bsa.md`).
- 247 loose MP3 files: 199 under `Data\Music\`, 48 radio songs under
  `Data\Sound\songs\` [observed].

## Tooling decisions

- Static analysis of the EXE is blocked (above). Ghidra remains useful for the
  unprotected DLLs only if ever needed; none are engine code.
- Corpus ground truth for Layer 1 is produced by two independent readers written from
  the spec notes (Rust candidate, Python oracle) plus, on the user's machine, FNVEdit
  exports. The HEDR record count provides a third, Bethesda-authored check.

## Fallout 3: the program file `Fallout3.exe`

What this repository can and cannot say (2026-12-22, #40):

- **Nothing in the code opens `Fallout3.exe` or `Fallout3Launcher.exe`.** The launcher only
  declines to start a program that sits inside the game folder
  (`crates/nvf-launcher/src/launch.rs`); install detection reads `Data\Fallout3.esm`,
  Steam's manifests and the shipped ini. [observed: this repository's source, 2026-12-22]
  The launcher beside `Fallout3.exe` is named `Fallout3Launcher.exe`, not
  `FalloutLauncher.exe` as this note and the code said until 2026-12-26 [observed: the
  install below]. Nothing turned on the name: the check is by folder, not by file name.
- **No fact in the notes or the code is attributed to the program file**: no address, no
  layout, no string, no built-in setting value. The level 1 to 20 karma titles, which the
  masters do not hold, are deliberately not transcribed
  (`crates/fnv-game/src/karma_titles.rs`).
- **The build the Fallout 3 observations name is "Fallout 3 GOTY 1.7.0.3".** How that
  version was read (the version resource, a store page, the launcher's window) and which
  edition it was (Steam, GOG, retail) are **not recorded**. [hypothesis] until the
  contributor of the native Fallout 3 work says; nothing else may be read from the file
  to find out. The New Vegas section above read `FalloutNV.exe`'s version resource, import
  table and plain strings; no such reading of `Fallout3.exe` is recorded or needed.
  The later Fallout 3 work (#48, #49) names **1.7.0.4** instead; how *that* was read is
  likewise not recorded, and it is not attributed to the program file. What identifies the
  install those facts come from is Steam's manifest, below, which carries no version string
  of the game's own: it gives app `22370` and buildid `14365463` [observed 2026-12-26].
- **The rule** (LEGAL.md, CONTRIBUTING.md rule 2): the file is never disassembled,
  decompiled, unpacked or searched for strings, whether or not that edition's copy is
  protected.
- **There are no goldens and no capture tool for Fallout 3.** Everything above in this
  note about ground truth and runtime capture is New Vegas 1.4.0.525.

## Fallout 3: the install looked at (Steam GOTY, 2026-12-26)

The install the layout facts below come from (#48): **Fallout 3 Game of the Year, Steam app
22370**, in a Steam library on Linux, read-only with `ls`, `cat` and `grep`; no tool was
built for it and **nothing was read from `Fallout3.exe`, `Fallout3Launcher.exe` or the
G.E.C.K.** Everything below is a file name, a folder listing, a numeric id or a key of a
shipped plain-text configuration file. The same install answered §8 item 1's GMST scan and
holds the saves of [save-files.md](save-files.md) §9 (#49). It is a different copy from the
**GOG 1.7.0.3** one the record reads of 2026-12-24 used
([fallout3-support.md](fallout3-support.md) §2), so an edition difference would show as a
disagreement between the two; none has appeared yet.

- **Steam's manifest** `steamapps\appmanifest_22370.acf`, beside `steamapps\common` [observed]:
  `"appid" "22370"`, `"name" "Fallout 3 - Game of the Year Edition"`, `"installdir"`
  `Fallout 3 goty`, `"buildid" "14365463"`, and `"language" "english"` in `UserConfig` (which
  is what `steam::manifest_language_for` reads).
- **The game folder** [observed]: `Fallout3.exe`, `Fallout3Launcher.exe`, `Fallout3 - Garden
  of Eden Creation Kit.exe`, `Fallout_default.ini`, the four quality presets
  (`low/medium/high/VeryHigh.ini`), `binkw32.dll`, `libvorbis.dll`, `libvorbisfile.dll`,
  `steam_api.dll`, `atimgpud.dll`, `MainTitle.wav`, `Readme.txt`, `installscript.vdf`, and
  the folders `Data`, `DotNetFX` and `Fallout3`. The Bink and Vorbis DLLs are the same
  third-party components the New Vegas section identifies.
- **`Data`**, 27 entries [observed]: `Fallout3.esm`; the six base archives; the five add-on
  masters, each with a `<name> - Main.bsa` and a `<name> - Sounds.bsa`; `Credits.txt`,
  `DLCList.txt`, and the folders `Music`, `Shaders` and `Video`. There is **no** `Update.bsa`,
  `Fallout - Textures2.bsa` or `Fallout - Voices1.bsa` — New Vegas has all three.
  `Data\Video\Fallout INTRO Vsk.bik`, which the shipped ini names, is present.
- **`Data\DLCList.txt`**, 71 bytes, five lines, no trailing newline [observed]:
  `Anchorage.esm`, `ThePitt.esm`, `BrokenSteel.esm`, `PointLookout.esm`, `Zeta.esm`. The
  file the code already called canonical exists and holds exactly the order it assumed.
  That the game *loads* them in that order is still [hypothesis]: the file is a list, and
  no load order of the running original was looked at.
- **`Fallout_default.ini`** [observed]: `SArchiveList` names the six base archives in the
  order `fnv_vfs::FO3_DEFAULT_ARCHIVE_LIST` has them; `SCharGenQuest=0001f388` (capital `S`,
  lower-case hex — a reader must match the key without case, #50); `sIntroMovie=Fallout
  INTRO Vsk.bik`; `SLocalSavePath=Saves\`; `SMainMenuMovieIntro` empty.
- **`installscript.vdf`**, Steam's shipped install script (plain text, not a program)
  [observed]. Two things follow from it:
  - Its `Copy Folders` step copies the game folder's own `Fallout3\` subfolder into
    `%USER_MYDOCS%\My Games\Fallout3`. That is the game's own installer naming the per-user
    folder **the write guard rests on**, and it explains the `Fallout3\FalloutPrefs.ini`
    sitting inside the game folder: it is what that step copies.
  - Its .NET step's `HasRunKey` names `Software\Valve\Steam\Apps\22300` — the base edition's
    app id, inside the GOTY's own depot. [hypothesis] that 22300 is the base edition's id
    rather than some other Fallout 3 app; no base-edition install was looked at.
  Its `Registry` section would write `HKLM\SOFTWARE\Bethesda Softworks\Fallout3` with the
  install path; F3Forever reads no registry and does not need it.
- **What the per-user folder shows, and what it does not** [observed]. The Proton prefix for
  22370 has `Documents\My Games\Fallout3` holding `FalloutPrefs.ini`, `Saves\` and
  `steam_autocloud.vdf`. This is **not** evidence that the game wrote it: the prefix's
  registry has no `Bethesda Softworks` key, so the install script never ran there, and the
  contents are the owner's own files restored by Steam Cloud (saves written 2025-01-18, prefs
  2026-04-11, the folder itself made when the prefix was, 2026-12-23). It agrees with the
  install script; the install script is the source.
- **`%LOCALAPPDATA%\Fallout3` is still [hypothesis]**. The prefix has no such folder, and
  that settles nothing: Steam Cloud would not restore it and the game has not been started in
  this prefix. The install script names only `My Games`. What would settle it: start the
  original once and list Local AppData — and, while there, read the order its own
  `plugins.txt` gives the add-ons.

## Fallout 3 (native: install detection)

How F3Forever recognises a Fallout 3 install and what it expects in it
(`fnv_install::GameKind::Fallout3`, `fnv-vfs`, `nvf-launcher`). Written up 2026-12-22 (#41,
#42) with no Fallout 3 install at hand, where "as the contributor states" marked a value
whose tool and date were not recorded; the bullets below were checked against the install of
the section above on 2026-12-26 (#48), and each says which it now is. The program file
`Fallout3.exe` is not covered here. Index of the Fallout 3 facts:
[fallout3-support.md](fallout3-support.md).

- **Which game a folder is** [design]. `Data\Fallout3.esm` without `Data\FalloutNV.esm`
  is Fallout 3; with both (Tale of Two Wastelands) the folder is New Vegas
  (`fnv_install`'s `detect_game_kind`).
- **Steam app ids**. 22370 for the Game of the Year edition [observed: 2026-12-26, that
  install's manifest] and 22300 for the first release [observed: the GOTY's
  `installscript.vdf`; hypothesis: that it is the base edition's]
  (`steam::FO3_APP_IDS`), used to find `appmanifest_<id>.acf` for the install's language.
- **Folder names**. In a Steam library `Fallout 3 goty` [observed: 2026-12-26, the
  manifest's `installdir` and the folder itself], then `Fallout 3` [hypothesis: the base
  edition's, none looked at]; GOG's default `C:\GOG Games\Fallout 3 GOTY` [hypothesis: the
  folder GOG's installer makes. A GOG 1.7.0.3 copy was read for §2's record EDIDs on
  2026-12-24 ([fallout3-support.md](fallout3-support.md) §2), but its folder is not recorded
  here; whoever has it can settle this line] (`nvf_launcher::launch::STEAM_GAMES`,
  `usual_game_folders`). They only fill the Game folder box.
- **Required files** [observed: Fallout 3 GOTY, Steam, 2026-12-26]. `Fallout3.esm` and the
  six archives of `Fallout_default.ini`'s `[Archive] SArchiveList`: `Fallout - Textures.bsa`,
  `Fallout - Meshes.bsa`, `Fallout - Voices.bsa`, `Fallout - Sound.bsa`,
  `Fallout - MenuVoices.bsa`, `Fallout - Misc.bsa` (`fnv_install::FO3_REQUIRED_DATA_FILES`,
  `fnv_vfs::FO3_DEFAULT_ARCHIVE_LIST`, mounted in that order) — that key's value, and all
  seven present in `Data`. That a Fallout 3 `Data` folder has no `Update.bsa`,
  `Fallout - Textures2.bsa` or `Fallout - Voices1.bsa` is [observed: the same folder's 27
  entries].
- **Add-ons and their order** [observed: Fallout 3 GOTY, Steam, 2026-12-26,
  `Data\DLCList.txt`]. `Anchorage.esm`, `ThePitt.esm`, `BrokenSteel.esm`,
  `PointLookout.esm`, `Zeta.esm` (`fnv_install::FO3_ADDON_MASTERS`,
  `fnv_vfs::FO3_DEFAULT_PLUGINS`). That the original loads them in that order after
  `Fallout3.esm` is [hypothesis: the file is a list; the running game's load order was not
  looked at].
- **The user folder's name**. `Documents\My Games\Fallout3` is [observed: Fallout 3 GOTY,
  Steam, 2026-12-26, the shipped `installscript.vdf`'s `Copy Folders` step]. The same name
  under `%LOCALAPPDATA%` is [hypothesis: that installer names only `My Games`; by analogy
  with New Vegas's `FalloutNV` [documented: community/xEdit docs]] (`GameKind::user_dir_name`,
  `original_user_dir_for`, `original_load_order_dir_for`). **The write guard rests on this
  name**: F3Forever refuses to write into those two folders by this name, so a wrong name
  would leave the original's real folder unguarded. The section above says what the folder in
  a Proton prefix does and does not show.
- **INI defaults** [observed: Fallout 3 GOTY, Steam, 2026-12-26, `Fallout_default.ini`].
  `SCharGenQuest=0001f388` (so spelled: capital `S`, lower-case hex) and
  `sIntroMovie=Fallout INTRO Vsk.bik`, whose film is in `Data\Video`, used when
  `F3Forever.ini` has neither key
  (`nvf_launcher::start::FO3_DEFAULT_QUEST`, `FO3_DEFAULT_FILM`;
  `nvf_play::game_start::FO3_DEFAULT_CHARGEN_QUEST`, `FO3_DEFAULT_INTRO`). New Vegas's
  own `Fallout_default.ini` names the same film [documented, `nvf_play::game_start`].
  What the quest is called: [fallout3-support.md](fallout3-support.md) §2.
