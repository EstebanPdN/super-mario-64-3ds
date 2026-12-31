<h1 align="center">Super Mario 64 3DS</h1>

<p align="center">
  <a href="https://github.com/EstebanPdN/super-mario-64-3ds/releases"><img src="https://img.shields.io/github/v/release/EstebanPdN/super-mario-64-3ds?include_prereleases&amp;sort=date&amp;display_name=tag&amp;label=release&amp;color=207451" alt="Newest release including prereleases" height="22"></a>
  <a href="docs/COMPATIBILITY.md"><img src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Festebanpdn.github.io%2Fforge-store.html&amp;query=%28%2F%2F%2A%5B%40data-store-repo%3D%27EstebanPdN%2Fsuper-mario-64-3ds%27%5D%2F%2F%2A%5B%40class%3D%27store-chip+is-console%27%5D%29%5B1%5D&amp;label=platform&amp;color=466982" alt="3DS compatibility in the Forge catalog" height="22"></a>
  <a href="https://github.com/EstebanPdN/super-mario-64-3ds/releases"><img src="https://img.shields.io/github/downloads/EstebanPdN/super-mario-64-3ds/total?label=downloads&amp;color=29698A" alt="Downloads of all GitHub release assets, including checksums and QR codes" height="22"></a>
  <a href="https://github.com/EstebanPdN/super-mario-64-3ds/actions/workflows/host.yml"><img src="https://img.shields.io/github/actions/workflow/status/EstebanPdN/super-mario-64-3ds/host.yml?branch=main&amp;label=host" alt="Status of host" height="22"></a>
  <a href="https://github.com/EstebanPdN/super-mario-64-3ds"><img src="https://img.shields.io/github/stars/EstebanPdN/super-mario-64-3ds?style=flat&amp;color=a56c19&amp;label=stars" alt="GitHub stars" height="22"></a>
</p>

<p align="center">
  <img src="docs/images/showcase-rounded.webp" alt="Super Mario 64 3DS on a New Nintendo 3DS XL: Yoshi in front of Peach’s Castle on the upper screen and the castle grounds map on the touch screen" width="1200">
</p>

<p align="center">
  <strong>A native Super Mario 64 DS port for Nintendo 3DS.</strong>
</p>

<p align="center">
  <a href="#download-and-installation">Download</a> ·
  <a href="https://estebanpdn.github.io/super-mario-64-ds.html#install">Data preparation guide</a> ·
  <a href="#features">Features</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="CONTRIBUTING.md">Contribute</a> ·
  <a href="#community-and-bug-reports">Community</a>
</p>

<p align="center">
  <a href="https://estebanpdn.github.io/"><img src="docs/images/website.svg" alt="Website" width="142" height="46"></a>
  <a href="https://estebanpdn.github.io/discord"><img src="docs/images/discord-official.svg" alt="Join Discord" width="166" height="46"></a>
  <a href="https://www.youtube.com/@EstebansForge"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/youtube.svg" alt="YouTube" width="142" height="46"></a>
  <a href="https://www.patreon.com/c/EstebanPdN"><img src="docs/images/patreon.svg" alt="Support on Patreon" width="216" height="46"></a>
</p>

<!-- <a href="https://ko-fi.com/estebanpdn"><img src="docs/images/kofi.svg" alt="Support EstebanPdN on Ko-fi" width="190" height="46"></a> -->

A native Nintendo 3DS adaptation of **Super Mario 64 DS**, based on
[Sébastien Breton’s native port](https://github.com/SebastienBreton/sm64ds-3ds)
and [Tango’s decompilation](https://github.com/tangosdev/sm64ds-decomp), with
analog movement, a touch interface and configurable camera and presentation.

This project was developed with the help of [OpenAI Codex](https://openai.com/codex/) and [Claude Code](https://claude.com/product/claude-code). Learn more about the development process [here](AI_DEVELOPMENT.md).

Runs on Old and New Nintendo 3DS: 30 FPS on Old 3DS and 60 FPS on New 3DS by
default, with stereoscopic 3D.

## Features

<table>
  <tr>
    <td width="50%" valign="top"><strong>Explore with analog controls</strong><br>Circle Pad movement, touch controls and a free C-stick camera on compatible systems. Configurable movement modes.</td>
    <td width="50%" valign="top"><strong>Made for two screens</strong><br>Native upper-screen 3D, stereoscopic presentation and dedicated lower-screen pause and options menus.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>Prepare once, load directly</strong><br>Forge 3DS Converter turns your European DS dump into one <code>data.sm64ds</code> file. The game loads it directly from the SD card.</td>
    <td width="50%" valign="top"><strong>Keep settings and track problems</strong><br>Persistent options, audio controls, backup recovery and a visible BUILD number for reproducible bug reports.</td>
  </tr>
</table>

The original simulation keeps its 30 Hz clock. **Lock FPS** (30, 60 or
Unlocked; 30 by default on Old 3DS and 60 on New 3DS) chooses whether each
update also shows an interpolated image. This is not a claim of sustained
60 FPS on either console model; see [compatibility and evidence](docs/COMPATIBILITY.md)
and the [automatic test mode](docs/TEST_MODE.md) used to measure it.

<a id="installation"></a>

## Download and installation

<p align="center">
  <a href="https://github.com/EstebanPdN/super-mario-64-3ds/releases/tag/v1.0"><strong>Stable v1.0</strong></a> · <a href="https://github.com/EstebanPdN/super-mario-64-3ds/releases/latest">Latest stable release</a>
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/super-mario-64-3ds/releases/download/v1.0/Super-Mario-64-3DS-v1.0.cia"><img src="https://raw.githubusercontent.com/EstebanPdN/forge.store/7d0fe7bce5b8e6afb5bab1da6c8a1ad6afc90298/docs/images/download-cia.svg" alt="Download CIA (v1.0)" width="210" height="46"></a>
</p>

[**Installation and data preparation guide on Esteban’s Forge**](https://estebanpdn.github.io/super-mario-64-ds.html#install)

Use your own European Super Mario 64 DS dump (**ASMP, revision 0**).

1. Open [Forge 3DS Converter](https://github.com/EstebanPdN/forge-3ds-converter/releases/latest)
   (1.6 or later), pick **Super Mario 64 DS** and your `.nds` file. It writes `data.sm64ds`.
2. Copy `data.sm64ds` to `SD:/3ds/sm64ds/`.
3. Download the CIA from the [latest release](https://github.com/EstebanPdN/super-mario-64-3ds/releases/latest) and install it with FBI,
   or install the game from Forge Store.

Launch the game, then touch the star on the lower screen to continue.

Use `SHA256SUMS.txt` from the release to verify the download. Keep ROMs,
generated data, firmware, saves and dumps private.

The [build guide](docs/BUILDING.md) describes the public source reference and
its development build. See [SD data and recovery](docs/SD-DATA.md) before
replacing a previous installation.

## Controls

| Input | Current use |
| --- | --- |
| Circle Pad | Analog movement; configurable sensitivity and run threshold. |
| A / B / X / Y, L / R | Game actions according to the selected controller and movement mode. |
| C-stick | Configurable camera on compatible New systems. |
| START | Open the in-game pause menu. |
| Touch screen | Original interactions, pause, controller and options menus. |
| 3D slider | Stereoscopic presentation where supported by the display path. |

Developer capture shortcuts and their disk-space implications are described
in [diagnostics](docs/DIAGNOSTICS.md).

## Documentation

| Guide | Purpose |
| --- | --- |
| [Documentation index](docs/README.md) | Current guides and historical investigations. |
| [Compatibility](docs/COMPATIBILITY.md) | Supported input, model profiles and validation limits. |
| [SD data](docs/SD-DATA.md) | ROM, companion, saves, settings and recovery. |
| [Building](docs/BUILDING.md) | Source pins, SDK, private inputs and packaging. |
| [Architecture](docs/ARCHITECTURE.md) | Startup, ownership, adapters, workers, caches and the native renderer. |
| [Testing](docs/TESTING.md) | ROM-free checks, ARM gates and emulator/hardware evidence. |
| [Test mode](docs/TEST_MODE.md) | The automatic SELECT+START level tour and its reports. |
| [Repository map](docs/REPOSITORY.md) | File placement and maintenance conventions. |
| [Source provenance](docs/UPSTREAM.md) | Dependencies, immutable pins and notices. |
| [Roadmap](docs/ROADMAP.md) | Remaining acceptance work. |

## Development

Requirements for portable checks: Git, Python 3.11+, CMake 3.20+ and a C++17
compiler. Clone with the public motion-library submodule:

<details>
<summary><strong>Clone and run the portable checks</strong></summary>

```sh
git clone --recurse-submodules https://github.com/EstebanPdN/super-mario-64-3ds.git
cd super-mario-64-3ds
python3 scripts/check-repository.py
python3 tools/setup_dependencies.py --backend-only
cmake -S . -B build/host -DCMAKE_BUILD_TYPE=Debug
cmake --build build/host --parallel 4
ctest --test-dir build/host --output-on-failure
```

</details>

The complete game additionally requires devkitPro/devkitARM, libctru,
Citro3D, the pinned Python packages and the local inputs listed in
[Building](docs/BUILDING.md). A clean source checkout does not contain
those game inputs. [Contributing](CONTRIBUTING.md) explains the checks and
compatibility contracts to preserve.

## Community and bug reports

[Join Discord](https://estebanpdn.github.io/discord) for discussion and testing.
Use [GitHub issues](https://github.com/EstebanPdN/super-mario-64-3ds/issues) for
reproducible bugs, including the visible BUILD number, console model and
steps to reproduce. Review logs and captures before sharing them; full
process dumps and game data must remain private.

## Credits

- Sébastien Breton and SM64DS 3DS contributors — the integrated native backend.
- Tango and sm64ds-decomp contributors — reconstruction, data formats and decoders.
- libsm64 and mkst/sm64-port contributors — the optional movement solver and reference logic.
- devkitPro, libctru and Citro3D contributors — Nintendo 3DS development tools and libraries.
- Nintendo — Super Mario 64 DS and original game content.
- EstebanPdN — adaptation, interface, diagnostics and maintenance, with help from Codex and Claude Code.

See the [full credits](docs/legal/CREDITS.md) and
[third-party notices](docs/legal/THIRD_PARTY_NOTICES.md).

## Use of AI

Everyone has explicit permission to let AI tools and agents access, clone and index this repository. You may provide EstebanPdN’s original code and documentation in this repository to any AI system for context, training or fine-tuning. You may also use AI to adapt and reuse those contributions in new projects, including commercial ones, without asking for further permission. Follow the licenses that apply to the code you use and keep all required notices. This permission excludes game data, game images and other third-party materials.

## License and legal notice

Licenses are component-specific. The native provider and NTR decoders retain
their MIT notices; libsm64 retains its CC0 text. Other dependencies retain
their own terms. [LICENSE.md](LICENSE.md) explains the scope; no blanket
license is assigned to Nintendo content or to every file in this repository.

This is an unofficial fan project, unaffiliated with Nintendo. Screenshots
and approved interface/packaging artwork depict Nintendo-owned content and
do not grant rights to the game or its trademarks.

---

<p align="center">
  <a href="https://estebanpdn.github.io/super-mario-64-ds.html">Esteban’s Forge</a> ·
  <a href="https://estebanpdn.github.io/discord">Discord</a> ·
  <a href="docs/README.md">Documentation</a> ·
  <a href="docs/legal/CREDITS.md">Credits</a> ·
  <a href="docs/legal/THIRD_PARTY_NOTICES.md">Third-party notices</a><br>
  <sub>Super Mario 64 DS belongs to Nintendo. This is an independent fan project.</sub>
</p>
