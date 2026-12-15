<div align="center">

# 🗡️ Slay the GBA

**Slay the Spire 2 demade for the Game Boy Advance — five heroes, five cartridges, one Spire to climb.**

*C++20 & Butano engine · 240×160 Pokémon-style battles · ~570 cards & ~300 relics · 100% autonomous AI-built fan game.*

<br />

[![CI](https://github.com/Boblebol/slay_the_gba/actions/workflows/ci.yml/badge.svg)](https://github.com/Boblebol/slay_the_gba/actions/workflows/ci.yml)
[![Release build](https://github.com/Boblebol/slay_the_gba/actions/workflows/release.yml/badge.svg)](https://github.com/Boblebol/slay_the_gba/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/Boblebol/slay_the_gba?style=flat-square&color=f59e0b)](https://github.com/Boblebol/slay_the_gba/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Boblebol/slay_the_gba/total?style=flat-square&color=0ea5e9)](https://github.com/Boblebol/slay_the_gba/releases)
[![Platform: GBA](https://img.shields.io/badge/platform-Game_Boy_Advance-5a2d82?style=flat-square)](#how-to-play)
[![Engine: Butano](https://img.shields.io/badge/engine-Butano_C%2B%2B20-f97316?style=flat-square)](https://github.com/GValiente/butano)
[![License: MIT (code)](https://img.shields.io/badge/license-MIT_(code_only)-22c55e?style=flat-square)](./NOTICE.md)

<br />

**[🌐 Website & ROMs](https://slay-the-gba.alexandre-enouf.fr/en/index.html)** · **[🇫🇷 French Site](https://slay-the-gba.alexandre-enouf.fr/)** · **[📦 Latest Release](https://github.com/Boblebol/slay_the_gba/releases/latest)** · **[▶️ How to Play](#-how-to-play)** · **[⚡ Build](#-build-from-source)** · **[📖 Story](https://alexandre-enouf.fr/blog/slay-the-gba-vibe-coding-game-boy-advance/?lang=en)**

</div>

<br />

| | | |
|---|---|---|
| ![Title screen](site/assets/screens/title.png) | ![Map of the Spire](site/assets/screens/map.png) | ![Combat](site/assets/screens/combat.png) |
| ![Card impact](site/assets/screens/impact.png) | ![Event](site/assets/screens/event.png) | ![Shop](site/assets/screens/shop.png) |

> [!NOTE]
> **🇫🇷 In-Game Language:** Every in-game text (cards, relics, events, menus) is in **French**, as is most of the companion website. If you know Slay the Spire, the card art, numbers, and intent icons carry you a long way.

---

## 🎉 100% Reached: Playtesters Wanted!

The implementation tracker ([`AVANCEMENT.md`](./AVANCEMENT.md)) is at **100%** since `v1.0.0`: every card, relic, potion, monster, boss, event, and Ancient of the Slay the Spire 2 data in the project bible (patch `v0.111.0` Beta) is in the game, and a full run works from the title screen to the final boss with all five heroes.

Download an edition, play a run, and **[report a bug](https://github.com/Boblebol/slay_the_gba/issues/new?template=bug_report.yml)** (French or English welcome) for any crash, softlock, balance issue, or text overflow — or reach out via [alexandre.enouf@gmail.com](mailto:alexandre.enouf@gmail.com).

---

## ✨ What's in the Game

| Pillar | What you get |
| :--- | :--- |
| **🕹️ Five Cartridges, One Per Hero** | Like classic multi-version handheld releases: **The Ironclad** (`slay_ironclad.gba`), **The Silent**, **The Defect**, **The Regent**, and **The Necrobinder** — each with its own card pool, starting relic, palette, title screen, and signature mechanic. |
| **🗺️ Full 3-Act Spire Run** | Neow at the start, branching paths, monsters, elites, multi-pool act bosses, events, shops, campfires, treasure, Ancients between acts, victory, and credits. |
| **🃏 Slay the Spire 2 Content** | ~570 cards, ~300 relics, potions, enchantments, curses, summons, orbs, and hero mechanics matching the reference values. |
| **🎵 Authentic 240×160 GBA UX** | Pokémon-style perspective, zooming card impacts, floating damage, mosaic deaths, synthesised 4-channel chiptune music & SFX, SRAM auto-save, Ascension levels, compendium, and run stats. |

---

## ▶️ How to Play

1. Download a `.gba` ROM from the [**website**](https://slay-the-gba.alexandre-enouf.fr/en/index.html#download) or the [**latest release**](https://github.com/Boblebol/slay_the_gba/releases/latest).
2. Open it in any GBA emulator: [mGBA](https://mgba.io/downloads.html) (desktop), Delta (iOS), My Boy! or RetroArch (Android).
3. Or flash it to a real GBA cartridge (EZ-Flash, EverDrive) and play on GBA, GBA SP, Game Boy Micro, or Nintendo DS.

**Combat controls:** `D-Pad` pick card · `A` play card & pick target · `B` cancel · `R`/`L` end turn (configurable preset) · `START` pause · `SELECT` deck viewer.

---

## ⚡ Build From Source

The build automatically falls back to Docker (`devkitpro/devkitarm`) when `devkitARM` is not installed locally.

```bash
git clone --recursive https://github.com/Boblebol/slay_the_gba.git
cd slay_the_gba

make ironclad      # build one cartridge (also: silent, defect, regent, necrobinder)
make roms          # build all five cartridges
make test          # run native C++20 engine tests (clang++, no GBA needed)
make play          # play the combat engine in your terminal
```

| Command | Purpose |
| :--- | :--- |
| `make roms` | Builds all 5 hero `.gba` cartridges |
| `make test` | Runs hardware-agnostic native C++20 unit tests |
| `make play` | Launches the interactive terminal combat prototype |
| `uv run scripts/build_gba_art.py` | Generates GBA sprites, backgrounds, font, and per-cartridge `card_art.h` |
| `uv run scripts/build_gba_audio.py` | Synthesises 8-bit WAV SFX and 7 looping 4-channel ProTracker themes |
| `make site` / `make site-build` | Regenerates instruction booklets (`bible/livrets_gba/`) and static fan site (`site/`) |
| `make progress` | Rewrites `AVANCEMENT.md` from `src/engine/` + `avancement.toml` |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Engine["Pure C++20 Engine<br/>(src/engine · Hardware-Agnostic)"] --> Tests["Native Host Tests & CLI<br/>(clang++ · make test / play)"]
    Engine --> GBA["GBA Presentation Layer<br/>(src/gba · Butano 240×160)"]
    Art["Art & Audio Pipelines<br/>(build_gba_art.py · build_gba_audio.py)"] --> GBA
    GBA --> ROMs["5 Hero .gba Cartridges<br/>(SRAM Save + mGBA Verified)"]
    Bible["Bible & Tracker<br/>(bible/data + avancement.toml)"] --> Site["Static Fan Site (FR & EN)<br/>(site/ · Netlify)"]
```

> No line of this game was written by hand: the code, tests, art pipeline, and docs were built by autonomous AI coding agents working through GitHub issues and PRs, verified with native tests and headless mGBA. Read the full story in the [blog post](https://alexandre-enouf.fr/blog/slay-the-gba-vibe-coding-game-boy-advance/?lang=en).

### Releases & Deployment

Version numbers follow the implementation tracker (`0.<whole%>.<patch>` → `1.0.0` at 100%). `.github/workflows/release.yml` runs tests, refreshes `site/` and `AVANCEMENT.md`, builds the 5 ROMs whenever game sources change, publishes them into `site/roms/`, updates `VERSION`, and creates the GitHub release `vX.Y.Z`. Netlify deploys via `make site-package`.

---

## 📖 Documentation

- **[`AVANCEMENT.md`](./AVANCEMENT.md)** — Live 100% implementation tracker across all 5 heroes.
- **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** — Build, tests, branch, and PR rules (plus [`AGENTS.md`](./AGENTS.md)).
- **[`SECURITY.md`](./SECURITY.md)** — Vulnerability reporting policy.
- **[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)** — Community standards.
- **[`NOTICE.md`](./NOTICE.md)** & **[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)** — License scope and third-party attributions.

---

## 🏆 Contributors

<!-- CONTRIBDEX:START -->
<p align="center">
  <a href="https://github.com/Boblebol"><img src="./.contribdex/chibi/boblebol.svg" width="84" alt="Boblebol (GOLD · 5663 pts)" /></a>
  <a href="https://github.com/claude"><img src="./.contribdex/chibi/claude.svg" width="84" alt="Claude (GOLD · 1259 pts)" /></a>
</p>
<p align="center"><sub><a href="https://github.com/Boblebol">@Boblebol</a> · <a href="https://github.com/claude">@claude</a></sub></p>
<!-- CONTRIBDEX:END -->

---

## ⚖️ Legal Notice, License & Credits

**Slay the GBA is an unofficial, non-commercial fan project.** It is not affiliated with, endorsed, sponsored, or approved by Mega Crit or Nintendo.

- *Slay the Spire*, *Slay the Spire 2*, their names, characters, card and relic texts, and artwork are the property of [Mega Crit](https://www.megacrit.com/). Illustrations under `bible/images/`, `graphics/`, and `site/` are Mega Crit's artwork reproduced for a free fan adaptation.
- *Game Boy Advance* is a trademark of Nintendo. No Nintendo code or BIOS is included; cartridges are homebrew built with devkitARM.
- The game is free and must never be sold or bundled with anything sold. Rights holders can open an issue or email [alexandre.enouf@gmail.com](mailto:alexandre.enouf@gmail.com) for prompt handling.
- **License:** Project code, hero battle sprites, synthesised music, and SFX are released under the [**MIT License**](./LICENSE). Mega Crit assets are **not** — see [`NOTICE.md`](./NOTICE.md) and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
- **Credits:** [Butano C++ Engine](https://github.com/GValiente/butano) by Gustavo Valiente · [Tonc: GBA Programming Guide](https://www.coranac.com/tonc/text/) by J Vijn · Built by [Alexandre Enouf (`@Boblebol`)](https://github.com/Boblebol) · [Portfolio](https://alexandre-enouf.fr).
