# Rising Lands — reimplemented engine (macOS and Windows)

[Versão em português](README.md)

> **Beta 14 — public test.** The fourteenth beta is out for macOS and Windows: download it from **[Releases → v0.1.0-beta.14](https://github.com/marciobarbato/rising-lands-public/releases/tag/v0.1.0-beta.14)**, play and tell us what you find. Fixes: **the mouse over a mine no longer stops the game on mission 20**, and **the AI finishes its buildings before moving in**. Since beta 13: **the helicopter always leaves the heliport** after a repair. Since beta 12: **an unfinished enemy warehouse** on screen no longer stops the game ("AffGame"), nor does arming the Nova near the map edge. Since beta 11: **laying a land mine** with the Bombardeiro no longer stops the game. Since beta 10: **stealing technology** with the archer works for any branch where the enemy is ahead, and the game says when there is nothing to steal (a rule change from the original). Since beta 9: the **E** key now sends the selected units to eat, and the game no longer stops with "AffInfoSelection … unit health outside captured" after a heliport repair. Since beta 8: a resource sack with no room on the map no longer stops the game. Since beta 7: an AI unit is never in two groups at once. Since beta 5: **redistribute discoveries** on the briefing (−/+ on the research pillars), and clicking a discovery's clapperboard opens its animation again. Since beta 4: **ROLAR COM WASD**. How to help: [call for testers](https://github.com/marciobarbato/rising-lands-public/issues/10).

This repository holds a reimplementation of the **Rising Lands** (1997, Microïds) game engine in Rust and native apps that run the game on top of it: the macOS app and the Windows client, now in **beta 14** (public test). The logic was ported routine by routine from the original executable and compared against it.

**The game is not included.** To play, you need the image of the **original Brazilian CD** of Rising Lands. On first launch the app reads all game data from that CD: graphics, palette, sounds, music, texts, stages and movies. No game data is distributed here, not even inside the app.

## Download and play (macOS)

1. Download the `.dmg` of the latest version from **[Releases](https://github.com/marciobarbato/rising-lands-public/releases)**. The current one is **beta 14** (`v0.1.0-beta.14`, public test). The app is signed with Developer ID and notarized by Apple.
2. Open the `.dmg` and drag **Rising Lands** to **Applications**.
3. Get the CD image (see "Where to get the CD").
4. Open the app. In the **"Rising Lands — importar o CD original"** window, click **Escolher o CD…** and select **RISING_LANDS_BR_.BIN**. The .CUE, an .ISO or the folder with the CD files also work, but music comes only from the .BIN.
5. The files are checked and copied to Application Support once (about 630 MB). After that the game opens straight into the original menu. To import again: **Jogo → Importar o CD novamente…**.

Requirements to play: a Mac with **Apple Silicon** and **macOS 13** or later. The app's interface is in Portuguese, like the game.

## Windows (beta)

The Windows client lives in [`windows/`](windows/README.md) and is in **beta 14**, with the same features as the macOS app. **Testing on a real Windows PC is left to the community** ([#10](https://github.com/marciobarbato/rising-lands-public/issues/10)): the author will not test on Windows.

1. Download `RisingLands-windows-x86_64.exe` from the latest release (currently beta 14, `v0.1.0-beta.14`, the same release as macOS) on **[Releases](https://github.com/marciobarbato/rising-lands-public/releases)**. Since pre-alpha 4 the client is x86-64 only: a PC with an ARM processor may run that `.exe` under Windows' own emulation, unsupported (pre-alphas 1 to 3 also carried an ARM64 `.exe`). Check it against the SHA-256 in the release notes. The `.exe` was built by GitHub Actions from this source (the `windows-client` workflow).
2. **SmartScreen warning:** the `.exe` is **not signed**, so Windows shows "Windows protected your PC". Click **More info**, then **Run anyway**. There is no plan to sign it; if you would rather not, build it yourself (see below).
3. On first launch a window asks for the CD: pick **RISING_LANDS_BR_.BIN** (or the .CUE, or an .ISO). The files are checked by SHA-256 and copied to `%LOCALAPPDATA%\RisingLands-ptbr\Dados`. Then the game opens in the original menu, with the game's original icon (the pumpkin, read from the imported `RISING.EXE`: no game bytes come with the download). **Coming from pre-alphas 1 to 3:** the CD imported back then has no sounds or music; use **Jogo → Importar o CD novamente…** (the game tells you once).

Requirements: 64-bit Windows 10 or 11, x86-64 (pre-alphas 1 to 3 also had an ARM64 build). It is a single `.exe`, with no installer and no extra DLLs.

What works:
- CD import (.BIN/.CUE, .ISO or the CD folder);
- the original menus: "Um jogador", "Novo jogo", briefing and objectives, pause (resume, objectives, abandon, restart), the result screen and next stage, credits and "Sair";
- **saves**: the original save and load lists and the window menu (**F5** quick save, **F9** quick load), with the stage-start autosave. The format is the macOS one: the `Partidas` folder works on both. Saves are in pre-alpha 2 and later;
- the **Options screen** in the original style, on the main and pause menus: difficulty, speed, **Atalhos modernos** (the key shortcuts and the Shift+click order queue) and **Caminhos melhores** (better unit paths), kept between games, with the macOS defaults (modern shortcuts on, better paths off; the modern shortcuts and better paths take effect from pre-alpha 3);
- the macOS **modern shortcuts**: the same digit twice centres on that group, **Home** goes to the last alert, **.** and **,** pick the next idle worker or soldier, **H** selects the sanctuary (pre-alpha 3 and later);
- the **key dialog** (the Options screen's "Configurar teclas" item or **Jogo → Configurar teclas…**), with the macOS rules: the game still receives only the original's 24 keys (pre-alpha 3 and later);
- the campaign, with the macOS host's mouse and keyboard, edge scrolling, fullscreen (**F11**), pause (**P**) and speeds (**+** and **−**: 0.5x, 1x, 2x and 4x).
- Parity with macOS: with the same input, the Windows driver and the macOS driver produce the same frames, tick by tick, the same menu walk and the same save files.

New in pre-alpha 4 (beta 1 is the same `.exe`):
- **audio**: sound effects and the **Áudio** menu (mute and volume for effects and music), **CD music** (read from the player's own .BIN/.CUE image), in-game event pictures (FLC) and the original **movies** ([#4](https://github.com/marciobarbato/rising-lands-public/issues/4));
- the window menu is now called **Jogo**, as on macOS (pause, speed, difficulty, Opções…, Atalhos modernos, Caminhos melhores and the saves), with **Gerenciar partidas salvas…** (rename, delete to the Recycle Bin), a **periodic autosave** every 5, 10 or 15 minutes of game time, **Importar o CD novamente…** (re-import the CD) and **Criar atalho na Área de Trabalho** (desktop shortcut);
- the game's **original icon** on the window, the taskbar and a Start menu shortcut (made once; the game also asks once whether you want a Desktop shortcut);
- a game saved from the pause list goes straight back into play when loaded, as in the original;
- the **order queue flags** (Shift+click) drawn over the map, as on macOS;
- a sharp picture on scaled screens (per-monitor DPI);
- x86-64 only: no ARM64 build.

New in beta 2: the per-frame volume the game sets (a moving vehicle's sound follows the camera, as in the original) and movie sound following the **Áudio** menu's music volume and mute.

New in beta 3: outside the map view (the bottom bar with the building icons, or the screen edge) the system arrow shows, as in the original, instead of the pointer vanishing; and soldiers' level icon no longer blinks in campaigns started before 2026-11-11. On macOS too.

New in beta 4: the **ROLAR COM WASD** option in the Options screen (off by default): W, A, S and D scroll the map like the arrows. On macOS too.

New in beta 5: the **REDISTRIBUIR DESCOBERTAS** option (−/+ on the briefing's research pillars; see "Controls") and the discovery clapperboard click, which now opens the animation as in the original. On macOS too.

Fix in beta 6: the game no longer stops with "iagWarAffecteEnnemy invalid group list" when the AI sends a group's units against whoever attacked it (player report: archers attacking green units). The original walks the group's list until the target's health is covered, even when the list loops back; the port stopped on the first loop. In the same review, three more AI routines that walk group lists (`iagWarAffecteEnnemy` through the city path, `iagUnitDeleteAllGroups` and `iagUnitReturnGroupToPool`) no longer stop earlier than the original: a list that loops back only stops the game where the original itself would freeze. On macOS too.

Fixes in beta 14 (reports from a player on mission 20): that mission's map has 21 mines and the game only keeps 20; moving the mouse over the one left out stopped the game ("MineGetCapacite invalid index"), and it now shows 0 stone. And the AI no longer moves into an unfinished building when its builder flees: it calls another builder, finishes the work and only then sends the colonist in. This changes a rule of the original game, on purpose. The exception is a clan's first sanctuary. On macOS too.

Fix in beta 13 (a report from a player on mission 19): after a repair, the helicopter often never left the heliport again. It is a fault of the original game: the repair usually goes a little past the maximum life, and the helicopter takes off only with its life exactly at the maximum. Life now goes back to the maximum when the repair ends. A helicopter already stuck in a save leaves too. On macOS too.

Fix in beta 12 (a report from a player on mission 19): attacking the builder of an enemy warehouse (Armazém) stopped the game with "AffGame at 0x00407dd3". When the builder dies, an enemy colonist can move into the site, and the engine did not accept an unfinished warehouse with an owner. Three more faults, found by a bot that tries every action in the game, are fixed too: arming the Nova near the right or bottom edge of the map, "better paths" with a destination outside the map, and a division by zero in the AI rules. On macOS too.

Fix in beta 11 (a report from a player on mission 18): laying a land mine with the Bombardeiro stopped the game with "AffVegetTerrain object code 70 outside validated catalog". The order already worked, but the mine was never drawn. It now shows as in the original, only to the player who laid it. On macOS too.

Change in beta 10 (a report from the beta 9 player): stealing technology with the archer often gave nothing, with no message. That was the original's behaviour: it only compares the branch the enemy is researching at that moment. Now any branch where the enemy is ahead counts, the one you are researching first, and the game says when there is nothing to steal. This is a deliberate rule change. On macOS too.

Fixes in beta 9 (reports from a player who is on mission 12 on Windows): the **E** key did nothing, because the app never delivered it to the engine; it now sends the selected units to eat, as in the original, and is listed in **Configurar teclas…**. And the game stopped with "AffInfoSelection … unit health outside captured 0..100 / max 100": in the original, the heliport repair leaves the unit slightly above its maximum health, and the health bar drawing did not accept that. On macOS too.

Fix in beta 8: beta 7 stopped with "SacDepot repeated-cell retry continuation" (player report, while destroying caves). When a resource sack no longer fits in a cell, the game looks for a free cell around it; if the whole area and the map corner are already full, the original repeats the search forever and freezes. That sack is now dropped and the game goes on. The same holds for a resource carried by a unit that dies and finds nowhere to fall. On macOS too.

Fix in beta 7: beta 6 still stopped with "iagWarAffecteEnnemy cyclic group list without progress" when archers attacked AI units (player report). The cause is in the original itself: an AI colonist that enters a building can leave it before the AI has moved it to another group, and ends up linked into two groups at once; the two lists merge and loop forever. The unit now leaves its old group before joining the new one, and a list that still loops without progress only ends that pass instead of stopping the game (the original would freeze). In the same review: an AI group no longer takes another player's units (a deleted group number could be reused by another player), and an invalid group number from the AI rules (`RISING.RUL`) counts as "no group". On macOS too.

Note: parity was checked on macOS, by building the Windows driver against the same engine. On real Windows, CI checks the build, the unit tests and the `.exe` itself without game data (engine self-test, the importer's refusals, the first start with the CD dialog, the drawing of the flags, the DPI handling and the audio). **One player is playing the campaign on Windows and has reached mission 12**; their reports led to the beta 9 fixes. If you have Windows and the CD, you can help a lot: say on [#10](https://github.com/marciobarbato/rising-lands-public/issues/10) what worked and what did not, or open an issue with the **Problema no jogo / Game problem** template and say it is Windows.

## Where to get the CD

The original Brazilian CD image can be found on the **Internet Archive**. Download **RISING_LANDS_BR_.BIN** and **RISING_LANDS_BR_.CUE**.

## Current state

- The campaign runs on all 25 stages. An automated bot played every one of them, each game up to 72,000 frames, with no engine stop. Missions 1 to 6 were also played by hand, to the end, without problems.
- Nobody has finished the whole campaign yet. That is where your testing helps.
- If the game reaches something not ported yet, it does not freeze silently: it shows a **stop panel** with the original routine's address. That text is the most useful part of a report.
- macOS: beta 14 (`v0.1.0-beta.14`; beta 1 was the same app as alpha 3), with the mine stop fix on mission 20 (MineGetCapacite), the AI finishing its buildings before moving in, the fix for the helicopter stuck on the heliport, the unfinished-warehouse stop fix (AffGame), the land mine one (AffVegetTerrain), technology theft from any branch, the E key (feed), the health-bar stop fix (AffInfoSelection), the SacDepot stop fix (a sack with no room), the AI group-list stop fixes (a unit in two groups), discovery redistribution, the discovery animations, WASD scrolling, the system arrow over the HUD bar, the per-frame volume, with the **Options screen**, the modern shortcuts and the Shift+click order queue, **better unit paths**, the **Áudio** menu and sounds that did not play before, the **saved-games manager** and the **periodic autosave** (see "Controls").
- Windows: beta 14 (`v0.1.0-beta.14`), x86-64 only; the mine stop fix on mission 20 (MineGetCapacite); the AI finishing its buildings before moving in; the fix for the helicopter stuck on the heliport; the unfinished-warehouse stop fix (AffGame); the land mine one (AffVegetTerrain); technology theft from any branch; the E key (feed); the health-bar stop fix (AffInfoSelection); the SacDepot stop fix (a sack with no room); the AI group-list stop fixes (a unit in two groups); discovery redistribution; the discovery animations; WASD scrolling; the system arrow over the HUD bar; the per-frame volume and movie sound at the music level; game, menus, saves, the Options screen, modern shortcuts, the key dialog, better unit paths, audio, CD music, event pictures, movies, the Jogo menu, the saved-games manager and the periodic autosave (see "Windows (beta)").
- Only the Brazilian Portuguese release of the game is supported.

## Controls

- **Speed:** menu **Jogo → Velocidade**, with 0,5x, 1x, 2x and 4x (15, 30, 60 and 120 frames per second). Normal speed (1x) is 30 frames per second. Shortcuts: **⌘]** faster, **⌘[** slower, **⌘P** pause and resume.
- **Saved games** (since alpha 3): **Jogo → Gerenciar partidas salvas…** lists the saves with name, stage and date, to **rename** them (the name shows in the game's lists) or **delete** them (to the Trash). The game pauses while the window is open. **Jogo → Salvamento automático** (off by default): every 5, 10 or 15 game minutes, in its own slot that never takes one of your positions; it shows in **Jogo → Carregar partida**.
- **Sound:** menu **Áudio**, with mute and volume (100%, 75%, 50%, 25%) for effects and music, kept and applied at once (since alpha 3).
- **Fullscreen:** menu **Janela → Tela cheia** (**⌃⌘F**). Fullscreen shows only the game, on black.
- **Moving around the map:** push the mouse against the edge. In fullscreen, move the mouse to the edge of the screen. In a window, the map scrolls while the mouse is inside the window, at its edge. The arrow keys also scroll. With **ROLAR COM WASD** on in the Options screen (since beta 4; off by default), **W**, **A**, **S** and **D** scroll like the arrows, unless you gave those keys another job in **Configurar teclas…**. On the Mac the key positions count (on an AZERTY keyboard, Z/Q/S/D).
- **Keyboard:** Enter, Esc, Space, arrows, Delete, X, **E** (the selected units go to eat; since beta 9), Tab (minimap) and the digits 0–9, as in the original. Keys can be remapped in **Jogo → Configurar teclas…**. The original's F11 (switch to 640x480) is not used.
- **Modern shortcuts** (Age of Empires II style; since alpha 3). Each shortcut becomes input the original already accepts (a key or a click), through the same path as the player's own input; nothing changes game state behind the game's back.
  - **N twice** (groups 1–9): selects the group and centres on it (the original's Shift+N). Ctrl+N, N and Shift+N stay as in the original.
  - **Home:** last alert (the original's X).
  - **.** (period): next idle worker. **,** (comma): next idle military unit.
  - **H:** selects the Sanctuary.
  - **Shift+click** on open ground with units selected: queues a waypoint. Units walk the waypoints in order, and a plain order replaces the queue. Waypoints show as small flags joined by a dashed line. In the original this click does nothing; the queue is an optional engine rule that follows the **Atalhos modernos** option. Changing the option applies to games started afterwards; the game in progress and its following stages keep the rules it started with, and a save keeps its own.
  - They are on by default. To turn them off, untick **Jogo → Atalhos modernos**. Keys can be remapped in **Jogo → Configurar teclas…**. The key shortcuts do nothing in menus, in the briefing or while paused.
- **Better unit paths** (optional, off by default; since alpha 3): menu **Jogo → Caminhos melhores**. Units plan the whole path before walking, a group spreads its goals instead of fighting over one cell, and a blocked unit waits and replans instead of giving up. Combat, AI and speeds do not change. It applies from the next stage start; a save keeps the rules of its game. Details in [docs/MODERN_PATHS.md](docs/MODERN_PATHS.md).
- **Redistribute discoveries** (since beta 5; the **REDISTRIBUIR DESCOBERTAS** option in the Options screen, on by default): on each mission's briefing, every research pillar gets a **−** below and a **+** above. − returns the pillar's last discovery as a free point; + spends a free point on that pillar's next discovery, in the game's order. − never removes what the mission grants by itself, + never goes past what the mission makes available (religion opens at mission 7), and the total never changes. Free points left over go back to their pillars when the mission starts. The result is always a split the original reaches by researching other branches, so saves stay the same.
- **Options screen** (since alpha 3): the **OPÇÕES** item on the wooden floor of the main and pause menus, or the menu **Jogo → Opções…** (**⌘O**), opens a screen in the game's look with modern shortcuts, better paths, difficulty, speed, WASD scrolling, discovery redistribution and key setup. During a game, **⌘O** first pauses the game, like Esc, and opens the screen over the pause menu. **Esc** or **Voltar** closes it. They are the same options as the app menus. The original game has no such screen; it is drawn only with material from your CD.

## Reporting problems

Open an issue in this repository with the **Problema no jogo / Game problem** template. It helps a lot to include:
- the macOS version and the Mac model;
- the stage and what you were doing;
- the whole text of the stop panel, if it appeared.

Screenshots and screen recordings are welcome. Do not attach saves or game files: they may contain original game data.

## How it was made

The reverse engineering was done with **Ghidra**, together with an x86 emulator that runs the original routines side by side with the port. Much of the port was done with the help of **Claude** (Anthropic's AI): reading the disassembly, writing the Rust code and building differential tests that compare each ported routine against the original executable. Code comments cite the original routine names and addresses.

## Building from source

Requirements: a Mac with Apple Silicon and macOS 13+, **Xcode Command Line Tools** (`xcode-select --install`) and stable **Rust** (https://rustup.rs).

```bash
./build-macos.sh
```

The app is written to `build/RisingLands.app`. To choose another output folder: `./build-macos.sh <folder>`. The default signature is ad hoc. To sign for distribution, set `RISING_SIGN_IDENTITY` to a Developer ID identity; `RISING_BUNDLE_ID` changes the app identifier.

Tests:

```bash
cargo test --locked --manifest-path engine/Cargo.toml
```
```bash
./macos/tests/run.sh
```

Windows client: from a Mac or Linux with mingw-w64, or on Windows with MSYS2/Git Bash. On Windows it also builds with Visual Studio (MSVC), for x64: `windows\build-msvc.ps1 -Test` in PowerShell. Details in [windows/README.md](windows/README.md).

```bash
rustup target add x86_64-pc-windows-gnu
```
```bash
./windows/build.sh test
```

The `.exe` is written to `windows/build/RisingLands.exe`.

Tests that need the original game files are skipped when the files are absent. With `RL_CD_ROOT` pointing at the CD folder, `cd_derived_assets` checks that the data computed from the CD (palette, tables, menu screens and terrain cache) equals the original's, byte for byte. What is and is not in this repository is listed in [PUBLICATION_AUDIT.md](PUBLICATION_AUDIT.md).

## Work fronts

What is being worked on, the state of each front and where outside help fits: **[docs/ROADMAP.md](docs/ROADMAP.md)**. Beta 1 (public test, macOS and Windows) came out on 2026-11-14, and beta 2 the same day; betas 3 to 5 on 2026-11-16, beta 6 on 2026-11-17, beta 7 on 2026-11-24, beta 8 on 2026-12-07, betas 9 and 10 on 2026-12-27, beta 11 on 2026-12-31, betas 12 and 13 on 2027-01-01, and beta 14 on 2027-01-02. The Windows client ([#1](https://github.com/marciobarbato/rising-lands-public/issues/1)) and audio and movies on Windows ([#4](https://github.com/marciobarbato/rising-lands-public/issues/4)) are done. Beta reports (Windows on a real PC, in-game checks, other CDs) all go to [#10](https://github.com/marciobarbato/rising-lands-public/issues/10). Before starting anything large, comment there.

## Help wanted

Everything goes through the call for testers, [#10](https://github.com/marciobarbato/rising-lands-public/issues/10) (or a new issue with the **Game problem** template):

- **Test Windows on a real PC:** only one player has reported playing on Windows so far (the campaign up to mission 12), and the author will not test on Windows. Reports from other PCs are still needed, above all on sound, music, movies, fullscreen, DPI and the mouse. [docs/WINDOWS_CLIENT.md](docs/WINDOWS_CLIENT.md) maps each part to the code.
- **In-game checks:** the ESPELHO spell, the druid and the fusion monastery, and the full campaign.
- **Other languages:** only the Brazilian CD works today. If you own another original CD (English, French...), say which, with just the file names and sizes. No translated game text may go into the repository.

## License

The source code in this repository is released under the MIT License (see [LICENSE](LICENSE)): anyone may read, use, modify and redistribute it. It covers the code only, not the original game.

## Rights

Rising Lands and all its original materials (graphics, sounds, music, texts, stages, movies and executable) remain the property of their rights holders. This repository distributes none of them and grants no license to them. Players use their own copy of the CD.
