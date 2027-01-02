# Six more Vault Hunters for Borderlands 4

This mod brings Maya, Axton, Salvador, Zer0, Gaige and Krieg from Borderlands 2 into Borderlands 4 as six additional playable classes. They have separate class selection entries; the original Borderlands 4 Vault Hunters remain available. This is not a collection of skins or a character replacement.

Each returning hunter has their BL2 body, heads, skins and voice, three action-skill choices, three full skill trees combining familiar BL2 skills with new ones, and their own class mods in the game's loot pools. The characters use BL4's movement and controls.

**Questions, bug reports or just want to talk Borderlands modding? Join the Discord:** https://discord.gg/Es9pqAknuV

## Meet the six hunters

- **Maya** - Control the battlefield with Phaselock, turn an enemy against its allies with Thoughtlock, or open a damaging rift with Phasebreach.
- **Axton** - Deploy a Sabre Turret, Rocket Turret or Minigun Turret. Choose the turret's weapon; his familiar turret skills still apply.
- **Salvador** - Choose Gunzerking with equipped guns, Twin Miniguns or Twin Sawed-Offs.
- **Zer0** - Cloak with Decepti0n and deploy a decoy, use Phant0m for a mobile sword-wielding decoy, or select 0verwatch for a ranged decoy.
- **Gaige** - Summon Deathtrap, choose Gun Arms for ranged attacks, or deploy three smaller companions with Little Traps.
- **Krieg** - Enter a Rampage with Buzz Axe Rampage, Sledgehammer or Twin Axes. Each changes his melee style while retaining the rest of the Rampage mechanics.

## What you need

- Windows and Borderlands 4 on Steam, build 26007962. **The setup refuses any other build**, so after a game update you need a new version of this mod first.
- A clean, installed Steam copy of Borderlands 2 with the Mechromancer and Psycho DLC. Tested build: 9218157.
- About 40 GB of free disk space while it builds.
- An internet connection for the first setup, when the compression library is needed.
- Single-player play. English is the only tested language.

The download is about 61 MB. It includes the installer, its source code, tools and data lists; it does not contain the games' models, textures, sounds or animations. It does contain BL2 skill, class-mod and skin names, descriptions and numerical data. The installer reads your own Borderlands 2 and Borderlands 4 installations and builds the playable content on your PC. You do not need to install Blender, Unreal Engine, .NET or Python separately.

## Installation

1. Back up your Borderlands 4 saves to a separate location before doing anything else.
1. Download the ZIP from the [Releases](../../releases) page, not the green Code button.
1. Extract the entire ZIP to a folder outside both game installations. Do not drop the ZIP straight into a game folder.
1. Close Borderlands 4. Double-click BL2 Hunters.cmd. A window opens; tick the hunters you want, all six or only some.
1. Press Install. Setup detects both Steam games, prepares the mod and installs it. If a game is not detected, press Change beside it and pick its folder.
1. Wait until setup reports a successful installation, then start Borderlands 4 through Steam and create a new character using one of the additional class choices.

A build on the development PC (16 threads, 32 GB RAM) takes about 55 minutes for all six hunters and about 17 for two; other PCs may take longer. Do not start BL4 while setup is working. Keep the installer folder and its build workspace until you have uninstalled the mod. The installer includes the BL4 mod loader; you do not need a separate manual SDK installation for this package.

**Important about the first internet connection:** retoc downloads the Oodle compression library from a public GitHub repository when the library is first required. Oodle itself is not in the ZIP. This download is required for processing the game files; this is not an update service. The mod does not update itself, and the installer is not intended to make any other internet requests.

## Updating

Already have an older version installed? You do not need to run the whole setup again.

1. Download the small Update ZIP from the [Releases](../../releases) page and extract it outside the game.
1. Close Borderlands 4 and the setup window.
1. Double-click BL2 Vault Hunters Update.cmd and press Update. If it asks for a folder, pick the build folder from your first setup (usually BL2HuntersBuild).

The updater replaces the mod's scripts and puts live numbers on the skill cards, in your own installed files. It needs an internet connection the first time. Your saves and your choice of hunters stay as they are. If the update is interrupted, run it again before you play. Installing again with an older package puts the older files back.

## Changing your choice

Start BL2 Hunters.cmd again, tick every hunter you want, including the ones you already have, and press Install again. The new selection replaces the installed one. Your saves are not touched, but do not load a save of a hunter you left out.

## Uninstalling

Back up your saves and close BL4. Start BL2 Hunters.cmd again and press Uninstall. The installer removes its managed mod files. The shared mod loader remains installed since other mods may need it.

**Do not try to load a save belonging to one of these six hunters without the mod installed.** These are additional class identities and the unmodified game cannot load them correctly. Keep separate backups of those characters, including before any game or mod update. Use a stock character if you want to play without the mod.

Please do not share the locally generated game content, even with another player. Share only an authorized installer/source package; each player needs their own games.

## Known limits

- This is a single-player release. Co-op, other launchers, other game builds, non-English versions and other PCs have not been tested. Compatibility with arbitrary other mods is not established.
- The original gameplay kits have been adapted to BL4, rather than reproducing every BL2 engine behavior. Some triggers and effects still need more playtesting. In particular, Gaige's full 400-stack Anarchy limit and Krieg's slide, mantle and ground-slam skill triggers have not yet been confirmed in normal play.
- Not all story scenes have been tested with every hunter. Some movement or presentation differences may show up. Several voice triggers, such as chest opening, are not connected yet; overlapping NPC dialogue can also briefly go quiet when the replaced player voice is muted.
- Some cosmetic skins need more visual checking. Three of Gaige's skins fall back to her default head texture where the original skin has no separate head texture. Not every combination of head and skin has been tested in the final installer.

## Questions and troubleshooting

**My antivirus warns about the installer. What should I do?**
This package contains executable modding tools and a game SDK loader. Security software may flag those files. A warning is not proof of a false positive. Check the download source, review NOTICE.txt and the included tool sources/links, and scan the archive. Do not disable your antivirus as a blanket fix. If a warning remains, stop and report the exact detection and tool name so it can be investigated.

**Setup stopped or the window was closed.**
Start BL2 Hunters.cmd again from the same extracted folder and press Install. Setup can resume completed, verified stages. Read the reported error first, and make sure both games are installed, BL4 is closed, enough disk space is available and the first Oodle download can finish. If it still fails, report the failed step and a redacted setup log here or on [Discord](https://discord.gg/Es9pqAknuV); remove account names, personal paths and save data before sharing logs.

**Steam updated my game. Can I keep playing?**
The tested Steam builds are listed above. The mod was made for one exact game build, and the setup stops on any other. Back up your saves, keep the old mod files, and wait for a compatible release. Do not load these additional classes unmodded while waiting.

**Can I use the generated files on a friend’s PC?**
No. They contain game-derived content and are intended to stay local. Each player must generate their own files from their own installed game copies.

## AI disclosure
Most of the code, setup tooling, data conversion, skill implementation and interface work were created or revised using AI assistants, principally Anthropic Claude and OpenAI ChatGPT/Codex. AI tools also drafted this page. Human direction, local testing and feedback were used to guide and check the work. The characters' original appearance and voices are sourced from the player's installed games rather than made available as a bundled asset collection. 

## Credits and source links

Thanks to the original Borderlands developers and all of the open-source tool developers who made this possible. This is an unofficial fan project and is not affiliated with, sponsored by or approved by Gearbox or 2K.

- **BL4 Character Swapper** by Squ1ggs - the mod's package-loading code is adapted from its imported package loader (GPL-3.0-or-later). [Source](https://github.com/Squ1ggs/Bl4SDKmods).
- **lzokay** by AxioDL contributors - algorithm used by the local BL2 package reader (MIT). [Source](https://github.com/AxioDL/lzokay).
- **Python 3.13** - Python Software Foundation and CPython contributors (PSF). [Project](https://www.python.org/).
- **NumPy** - NumPy Developers (BSD). [Project](https://numpy.org/).
- **Pillow / PIL** - Jeffrey 'Alex' Clark, Fredrik Lundh and Pillow contributors (MIT-CMU). [Project](https://python-pillow.org/).
- **UE Viewer (umodel)** - Konstantin Nosov (Gildor), with its contributors. [Project](https://www.gildor.org/en/projects/umodel). See the included licence.
- **SDL2** - SDL contributors, supplied with UE Viewer. [Project](https://www.libsdl.org/).
- **vgmstream** - Adam Gashlin, Fastelbja, Ronny Elfert, bnnm, Christopher Snowhill, NicknineTheEagle, bxaimc, Thealexbarney, CyberBotX, EdnessP and the other contributors (ISC-style; full credit in COPYING). [Source](https://github.com/vgmstream/vgmstream).
- **FFmpeg** - FFmpeg developers and contributors, libraries used with vgmstream. [Project](https://ffmpeg.org/). See the component licence documentation for the actual build.
- **retoc** - Truman Kilen (trumank), Archengius and contributors (MIT). [Source](https://github.com/trumank/retoc).
- **repak** - Truman Kilen (trumank), spuds and contributors (MIT or Apache-2.0). [Source](https://github.com/trumank/repak).
- **uextract** - monokrome and contributors to the BL4 Toolkit (BSD-2-Clause). [Source](https://github.com/monokrome/bl4).
- **NcsParser** - Cr4nkSt4r and contributors (AGPL-3.0; separate program). [Source](https://github.com/Cr4nkSt4r/Borderlands-4.NcsParser).
- **Oak 2 Mod Manager 0.3 and unrealsdk** - Borderlands PythonSDK team and contributors (LGPL-3.0). [Mod manager source](https://github.com/bl-sdk/oak2-mod-manager) / [SDK source](https://github.com/bl-sdk/unrealsdk).

Oodle is a separate compression library and is not included in the download. Other bundled components retain their own licences and notices. See NOTICE.txt and the licences accompanying the tools for full attribution.

## Licence
The mod's own source code is provided under the GNU General Public License, version 3 or later (GPL-3.0-or-later), including adapted GPL-covered code. The source is included with the installer; see LICENSE. You may modify and redistribute code covered by that licence under its conditions. Third-party programs retain their own licences. The licence does not grant rights to Borderlands game assets, proprietary libraries, names, scripts or other third-party material; locally generated packs must not be redistributed. All game characters and related intellectual property belong to their respective owners.
