# KirBA

**AAL > TNRP > KIRBA**

KirBA is a free fan project by Animorph Allocations (AAL), from the makers of The Nimbus Recompilation Project (TNRP). It is a small native app for Linux, Windows and Android that holds two classic Game Boy Advance Kirby co op adventures. There is no emulator underneath. You bring your own game files.

**Official website:** [nimbusrecomp.org](https://nimbusrecomp.org/)

## The two KirBA games

Both cartridges live together in one library, one app and one crossplay lobby for Linux, Windows and Android:

* **Kirby & The Amazing Mirror (GBA, USA)** (in app card: Dream Quest: Amazing Mirror, game ID B8KE01): 1 to 4 players co op across Linux, Windows and Android, with online rollback, Quick Match and local play on one device.
* **Kirby: Nightmare in Dream Land (GBA, USA)** (in app card: Dream Quest: Nightmare Land, game ID A7KE01): 1 to 4 players co op across Linux, Windows and Android, with online rollback, Quick Match and local play on one device.

What sets KirBA apart:

* One finished native app for Linux, Windows and Android. Nothing to build.
* Online co op for 2 to 4 players with rollback and crossplay across Linux, Windows and Android, with Quick Match, public games, friends and parties.
* Local multiplayer for 2 to 4 players on one device.
* Crisp original pixel art scaled up to 8x at the original 59.7 frames per second. Optional compressed HD asset packs arrive in a future update.

## Online play: rollback, with the numbers

Online play uses rollback. Your own buttons act at once, the other players' inputs are predicted, and when a prediction turns out wrong the game quietly rewinds and replays the few frames in question. A short loss of signal does not freeze the game.

* Input delay: 1 frame on fast links.
* Prediction window: up to 45 frames for 2 players and 30 frames for 3 or 4 players.
* Every 60 frames all players compare the complete game state. A single difference is reported as a desync.
* Automatic direct path punching with relay fallback keeps play smooth across home networks and mobile connections.

Measured on Alpha 1.0 release candidates across Linux, Windows and Android:

* Kirby & The Amazing Mirror, 4 players online across Linux and Windows: 24,599 frames, 1,227 state comparisons, **0 desyncs**.
* Kirby: Nightmare in Dream Land, 4 players online across Linux and Windows: 24,590 frames, 1,227 state comparisons, **0 desyncs**.
* Kirby & The Amazing Mirror, 2 players Quick Match online: 24,471 frames, 407 state comparisons, **0 desyncs**, 0 stalls.
* Kirby & The Amazing Mirror, Windows and Android handheld online: 23,129 frames, 385 state comparisons, **0 desyncs**, 0 stalls, 59.7 frames per second.
* Kirby: Nightmare in Dream Land, Linux and Android handheld online: 26,794 frames, 446 state comparisons, **0 desyncs**.

## Downloads

**[KirBA Alpha 1.0 releases](https://github.com/AAL-TNRP-TRIBA/KirBA/releases)** for Linux, Windows and Android will be posted here as soon as final builds upload. Every file carries a SHA256 checksum beside it, and the release is also linked from [nimbusrecomp.org](https://nimbusrecomp.org/).

Alpha 1.0 runs original pixel art scaled up to 8x. Optional compressed HD asset packs are in progress and arrive in a future update.

You need your own game files (USA versions). The app finds them with Find My Files. KirBA includes no game files, no ROMs and no BIOS files.

## Sibling projects from TNRP

KirBA's bigger sibling, [The Nimbus Recompilation Project](https://github.com/thebabyhippo303/nimbus-recompilation-project), holds sixteen native ports from four consoles in one app, with online crossplay across Linux, Windows and Android. Dragon Ball remains the heart of TNRP.

Alongside KirBA, the standalone GBA family from AAL and TNRP includes:

* **[TriBA](https://github.com/AAL-TNRP-TRIBA/TriBA)**: The Legend of Zelda: Four Swords, A Link to the Past (GBA) and The Minish Cap.
* **[SABA](https://github.com/AAL-TNRP-TRIBA/SABA)**: Sonic Advance, Sonic Advance 2 and Sonic Advance 3.

> **Legal notice:** KirBA includes only the native runtime. It includes no copyrighted game assets, ROMs or BIOS files. You need to supply your own legally dumped game files. KirBA is a fan project and is not affiliated with or endorsed by Nintendo or HAL Laboratory.
