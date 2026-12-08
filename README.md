# KygekJoinUI

[![Build](https://github.com/thebigcrafter/KygekJoinUI/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/thebigcrafter/KygekJoinUI/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/thebigcrafter/KygekJoinUI)](https://github.com/thebigcrafter/KygekJoinUI/releases)
[![Downloads](https://img.shields.io/github/downloads/thebigcrafter/KygekJoinUI/total)](https://github.com/thebigcrafter/KygekJoinUI/releases)
[![License](https://img.shields.io/github/license/thebigcrafter/KygekJoinUI)](LICENSE)
[![Discord](https://img.shields.io/discord/1087729577004122112?label=Discord&color=5865F2&logo=discord)](https://discord.gg/PykBfE2TZ9)

> [!IMPORTANT]
> Since version `2.2.3`, thebigcrafter's KygekJoinUI plugin is tailored mainly to work with the [Axolotl-PM](https://github.com/axolotl-pm/PocketMine-MP) server software. Plugin support on other post-PMMP forks are not guaranteed nor endorsed by thebigcrafter; if you would like to expand support into other post-PMMP forks, consider forking the [*`PM5-PMMP`*](https://github.com/thebigcrafter/KygekJoinUI/tree/pm5-pmmp) branch (which will bring you back to the original PMMP 5 version) into a new repository.

## Requirements

- PHP 8.4.
- Axolotl-PM API 5.0.0 minimum, with compatibility checked through PocketMine-MP release 5.52.0.

# 📖 About

A plugin for Axolotl-PM (PocketMine-MP API 5) that shows an information and guide UI when players join the server.

# 🧩 Features

* Simple Form and Modal Form mode
* Easy to set up (the plugin can be configured in `config.yml`)
* `config.yml` is updated automatically when a newer version is detected
* `config_old.yml` is created before `config.yml` is updated
* § can be used as formatting codes
* {line} can be used to break texts to a new line
* {player} can be used to display the player's name
* {online} can be used to display currently online players on the server
* {max_online} can be used to display maximum online players on the server
* {world} can be used to display the world name the KygekJoinUI shows
* Detects missing config file
* Command execute mode can be as console or player
* Add commands when player closes the KygekJoinUI by pressing the X button
* Automatic plugin update checker on server startup
* Add an image beside buttons
* You can set KygekJoinUI to only be shown to players joined the first time

# ⬇️ Installation

1. Download the latest plugin PHAR from [GitHub Releases](https://github.com/thebigcrafter/KygekJoinUI/releases).
2. Put `KygekJoinUI.phar` in the plugins folder.
3. Start or restart Axolotl-PM.
4. Edit the plugin in `plugin_data/KygekJoinUI/config.yml`.

# 🛠️ Development

Install the locked Composer dependencies and use [DevTools](https://github.com/AxolotlBucketLabs/DevTools) to package and validate the plugin PHAR. The packaging process resolves the pinned FormsUI and Hydrogen virions from `.poggit.yml`; the build tool revision belongs to the verified build environment rather than this user-facing documentation.

```sh
composer install
```

# ⚠️ Notice

If you update the plugin, a file called `config_old.yml` will be generated. It contains the previous `config.yml` data, which you can restore if needed.

# ⚖️ License

Licensed under the [GNU General Public License v3.0](https://github.com/thebigcrafter/KygekJoinUI/blob/main/LICENSE) license.
