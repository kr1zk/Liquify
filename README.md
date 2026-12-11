<div align="center">

# Liquify for Spicetify

**A liquid glass Spotify theme by NMW, ported from SpotiKit to Spicetify.**

[![Spotify 1.3.13](https://img.shields.io/badge/Spotify-1.3.13-1DB954?logo=spotify&logoColor=white)](https://www.spotify.com/download/)
[![Spicetify 2.46.7](https://img.shields.io/badge/Spicetify-2.46.7-F5C2E7)](https://spicetify.app/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue)](LICENSE.txt)

[Installation](#installation) · [Lyrics](#lyrics) · [Known issues](#known-issues) · [Building](#building-from-source) · [Credits](#credits)

![Preview](https://github.com/kr1zk/Liquify/blob/main/preview1.png?raw=true)

</div>

> **Liquify was created by [NMW](https://github.com/NMWplays).**
> The current version of Liquify is made for [SpotiKit](https://github.com/NMWplays/SpotiKit). This is a port of that version
> ([NMWplays/Liquify @ 7548edd](https://github.com/NMWplays/Liquify/tree/7548edd08447fbe84ec0fa19e9e1d206f01d366a))
> to Spicetify. It is an unofficial community port, not supported by NMW.

## Features

- Liquid glass panels, playbar, menus and dialogs
- Liquify Settings: backgrounds, accent and dynamic colors, fonts, player layout, animations
- Animated backgrounds (Kawarp), photo and video backgrounds from your computer
- Cover art effects, visualizers and a "next song" card

## Requirements

| | Version |
| --- | --- |
| Spotify Desktop | **1.3.13** (tested on 1.3.13.2972, Windows) |
| Spicetify | 2.46.7 |
| Lyrics extension | **[Liquid Lyrics for Spicetify](https://github.com/kr1zk/Liquid-Lyrics)** (recommended) or [Spicy Lyrics](https://github.com/Spikerko/spicy-lyrics) |

Other Spotify versions may work, but they are not tested.

## Lyrics

> [!IMPORTANT]
> **Use [Liquid Lyrics for Spicetify](https://github.com/kr1zk/Liquid-Lyrics)**, a port of NMW's [Liquid Lyrics](https://github.com/NMWplays/Liquid-Lyrics), the official lyrics extension for Liquify.
>
> [Spicy Lyrics](https://github.com/Spikerko/spicy-lyrics) from the Spicetify Marketplace also works.

## Installation

1. Download the latest release (or the repository as ZIP) and extract it.
2. Put the `Liquify-main` folder in your Spicetify `Themes` directory:

   | Platform | Themes directory |
   | --- | --- |
   | Windows | `%APPDATA%\spicetify\Themes\` |
   | Linux / macOS | `~/.config/spicetify/Themes/` |

   The folder must contain `theme.js`, `user.css` and `color.ini`.

3. Run:

   ```shell
   spicetify config current_theme Liquify-main
   spicetify apply
   ```

4. Open Spotify and click the Liquify gear in the top bar to open **Liquify Settings**.

<details>
<summary><strong>Updating</strong></summary>

Replace the files in the `Liquify-main` folder with the new ones and run `spicetify apply`.

</details>

<details>
<summary><strong>Uninstalling</strong></summary>

```shell
spicetify config current_theme ""
spicetify apply
```

</details>

## Installing Spotify 1.3.13

Use this if your Spotify is newer than 1.3.13, or if you want the version the theme is made for. Windows only.

1. Open [loadspot.pages.dev/versions](https://loadspot.pages.dev/versions), a community archive of full Spotify installers. It isn't run by Spotify.
2. Find **1.3.13.2972** and click the download button in the **x64** row. Use **arm64** only on an ARM PC, such as a Snapdragon laptop.
3. Close Spotify completely, including the tray icon, then run the installer.
4. Block updates right away, so Spotify doesn't update itself again:

   ```shell
   spicetify spotify-updates block
   ```

5. Re-apply Spicetify:

   ```shell
   spicetify backup apply
   ```

   If Spicetify reports an error about the Spotify version or the backup, run `spicetify restore backup apply` instead.

Your Spotify version under **Settings → About** should now read 1.3.13.

## FAQ

<details>
<summary><strong>Why isn't this fork on the Spicetify Marketplace?</strong></summary>

The Marketplace doesn't accept forks of themes that are already listed, so this version has to be installed manually. Follow the [Installation](#installation) steps. It takes about two minutes.

</details>

<details>
<summary><strong>Which Spotify version do I need?</strong></summary>

The `main` branch targets **Spotify 1.3.13**. To check your version, open Spotify, go to **Settings**, and scroll down to **About**.

- **1.3.13:** use the `main` branch.
- **Older than 1.3.13:** use the [`spotify-1.3.10` branch](https://github.com/kr1zk/Liquify/tree/spotify-1.3.10).
- **1.3.14 or newer:** not supported and not tested yet. Spicetify needs to support it first.

</details>

<details>
<summary><strong>The theme looks broken, or Liquify Settings don't change anything</strong></summary>

This almost always means the theme doesn't match your Spotify version. Spotify renames its internal classes in most updates, so a theme made for one version partly stops working on the next. The original Liquify is no longer updated, so it breaks on newer Spotify versions. Check your version and use the matching branch.

To stop Spotify from updating on its own and breaking the theme, run:

```shell
spicetify spotify-updates block
```

Run `spicetify spotify-updates unblock` when you want to update again.

</details>

<details>
<summary><strong>Spicetify says the theme can't be found</strong></summary>

GitHub ZIP files often extract to a folder inside another folder, such as `Liquify-main\Liquify-main\`. The folder in `Themes` must contain `color.ini`, `user.css`, and `theme.js` directly. Its name must match the name in the `spicetify config current_theme` command.

</details>


## Known issues

- Tested on Spotify **1.3.13**. There are some small visual bugs (alignment, spacing, some elements without glass). Nothing breaks the client.
- Some texts in the settings still mention SpotiKit or Liquid Lyrics. They come from the original theme.

Found a bug? Open an issue with your Spotify and Spicetify versions and a screenshot.

## Building from source

Requires Node.js 18+.

```shell
npm ci
npm run build
```

This creates `theme.js`. Edit `user.css` directly.

## Credits

- **[NMW](https://github.com/NMWplays)**: creator of [Liquify](https://github.com/NMWplays/Liquify)
- **[kr1zk](https://github.com/kr1zk/Liquify)**: separate Spicetify fork of an earlier Liquify version
- **[Liquid Lyrics for Spicetify](https://github.com/kr1zk/Liquid-Lyrics)**: Spicetify port of NMW's Liquid Lyrics
- **[Sanoojes](https://github.com/sanoojes)**: creator of [Glassify](https://github.com/sanoojes/spicetify-glassify), which inspired Liquify
- **[Spicy Lyrics](https://github.com/Spikerko/spicy-lyrics)** and **[Spicetify](https://spicetify.app/)**

Original Liquify community: [Discord](https://discord.gg/QRMnrgjhvq).

## License

Distributed under the [GNU Affero General Public License v3.0](LICENSE.txt), the same license as the original Liquify.
This port is a modified version of NMW's work. The changes are the Spicetify adaptation made in 2026.

`theme.js` bundles [@kawarp/core](https://www.npmjs.com/package/@kawarp/core) and [react-colorful](https://github.com/omgovich/react-colorful) (both MIT). See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
