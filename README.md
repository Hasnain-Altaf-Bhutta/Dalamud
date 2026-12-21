<div align="center">

# Dalamud

**The complete guide to the Dalamud plugin framework for Final Fantasy XIV**

Installation · Plugin Development · Components · FAQ · Troubleshooting

![FFXIV](https://img.shields.io/badge/Final%20Fantasy%20XIV-Plugin%20Framework-blue)
![Guide](https://img.shields.io/badge/Guide-Unofficial-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows-informational)

</div>

---

Dalamud is a plugin development framework for Final Fantasy XIV (FFXIV). It gives plugin developers access to game data, chat, overlays, and native interoperability features that add functionality and quality-of-life improvements to the game.

> **Unofficial guide repository:** This repository is an independent guide and overview maintained for learning purposes. It is not the official Dalamud source code and is not affiliated with the Dalamud team, goatcorp, XIVLauncher, or Square Enix. For the official project, visit [goatcorp/Dalamud](https://github.com/goatcorp/Dalamud).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Plugin Development](#plugin-development)
- [Components & Pipeline](#components--pipeline)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Links](#links)
- [Disclaimer](#disclaimer)

## Overview

Dalamud is normally used together with **XIVLauncher**, which installs, updates, and launches Dalamud for you. Players use Dalamud to install community plugins, while developers use its C# API to build those plugins.

This guide explains, in one place:

- What Dalamud is and how it works
- How to install it safely through XIVLauncher
- How plugin development works at a high level
- What each core component does
- Answers to common questions and problems

## Features

- **Plugin framework** — a structured API for building FFXIV plugins in C#
- **Game data access** — supported access to in-game data for plugins
- **Chat integration** — read and interact with in-game chat through the API
- **Overlays & UI** — custom windows and overlays drawn over the game
- **Quality-of-life plugins** — a large community plugin ecosystem
- **Managed updates** — XIVLauncher handles installation and updates

## Quick Start

Most players do **not** need to build or run Dalamud manually:

1. Download **XIVLauncher** from its official website.
2. Install and open XIVLauncher.
3. Sign in and launch Final Fantasy XIV through XIVLauncher.
4. Open the **Dalamud plugin installer** in-game.
5. Browse, install, and enable the plugins you want.

## Installation

See the full step-by-step [Installation Guide](docs/installation.md), including updating and first-time setup tips.

## Plugin Development

Developers build Dalamud plugins in C# against the official Dalamud API. Start with the [Plugin Development Guide](docs/plugin-development.md), then follow the official developer documentation and plugin submission rules maintained by the Dalamud team.

## Components & Pipeline

The official Dalamud project is made up of several components that work together to load the framework into the game:

| Component | Purpose |
| --- | --- |
| `Dalamud.Injector.Boot` | Starts the loading process |
| `Dalamud.Injector` | Loads Dalamud into the target process |
| `Dalamud.Boot` | Boots the .NET runtime and Dalamud |
| `Dalamud` | Core API, game bindings, and plugin framework |
| `Dalamud.CorePlugin` | Internal testbed for prototyping new features |

This table is a high-level summary only. The authoritative implementation and documentation live in the [official repository](https://github.com/goatcorp/Dalamud).

## Documentation

| Guide | Description |
| --- | --- |
| [Installation](docs/installation.md) | Install Dalamud through XIVLauncher, step by step |
| [Plugin Development](docs/plugin-development.md) | How Dalamud plugins are built |
| [FAQ](docs/faq.md) | Common questions, answered |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |

## FAQ

**Is this the official Dalamud repository?**
No. This is an unofficial guide. The official source code is maintained by goatcorp.

**Do I install Dalamud separately?**
For normal use, no. XIVLauncher installs and manages Dalamud for you.

More answers are in the [FAQ](docs/faq.md).

## Contributing

Corrections and improvements to this guide are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For bugs in Dalamud itself, use the official project's channels instead.

## Links

- [Dalamud](https://dalamud.com) — Dalamud guide website
- Official Dalamud repository: https://github.com/goatcorp/Dalamud
- Dalamud documentation: https://dalamud.dev/
- XIVLauncher: https://goatcorp.github.io/

## Disclaimer

Final Fantasy XIV is a trademark of Square Enix. This unofficial guide is provided for information only and is not affiliated with or endorsed by Square Enix, goatcorp, XIVLauncher, or the Dalamud team. Always download Dalamud and XIVLauncher from their official sources.
