## Buy me a coffee
<a href="https://www.paypal.me/60nza10"><img src="https://img.shields.io/badge/don-paypal-blue"></a>

##
<p align="center">
<img src="./assets/sample.gif" alt="sample" width="100%">
</p>

# television

Watch television (IPTV) and listen to world/Spanish radio over the internet with zero-memory streaming and instant 24h caching.

## [documentacion en espanol](./léeme.md)

## Table of Contents
- [Features](#features)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [Installation](#installation)
  - [Linux / Mac / BSD](#linuxmacbsd)
  - [Android (Termux)](#android)
  - [Windows](#windows)
- [Contribution](#contribution)
- [Credits](#credits)
- [License](#license)

# Features

1. Access to more than 7,000 live open TV channels worldwide (`iptv-org`), Spanish TDT (`TDTChannels`), and 70,000+ live world radio stations (cached persistently until `-R` / `alt-r`) (`Radio Browser`).
2. 100% legal, free, and written in pure POSIX `sh` with zero-memory `fzf` file redirection.
3. Fast 24-hour local caching (`--compressed --http2`) with instant refresh (`-R` or `alt-r`).
4. Unified favorites (`alt-f`, duplicate-free) across global TV, Spanish TDT, and Radio.
5. Rated-R content is not filtered; please be aware.
6. Out-of-the-box support for `mpv` on desktop and `termux-open` (VLC/MPV) on Android.

# Dependencies

### Essential

```text
- A player able to play m3u8/audio streams (mpv by default on desktop, termux-open on Android)
- awk (gawk / mawk / busybox awk)
- curl
- jq
- fzf
```

### Optional

```text
xdotool     - hide terminal window while playing on X11
notify-send - desktop notification when copying stream URL (alt-l)
```

# Usage

```text
options for television:
 -r     for radio (TDTChannels Spain with region/country columns)
 -e     for TV channels focused on Spain (TDTChannels with region/country columns)
 -w     for world radio (Radio Browser full catalog)
 -d     for downloading an iptv-org m3u playlist
 -f     to choose from favorites
 -E     to edit the favorites file
 -R     to force refresh the 24h channel cache (can be combined: television -R -e)
 -u     to update this script
 -v     to print version
 [noflag] for global TV search

keybinds inside fzf:
 enter  play video
 alt-d  detach player
 alt-a  play only audio
 alt-l  get stream link
 alt-f  add channel to favorites (duplicate-free)
 alt-r  refresh cache and reload menu
```

# Installation

### Linux/Mac/Bsd

```sh
git clone https://github.com/khonsaloh/television
cd television
sudo cp television /usr/local/bin/television
sudo chmod +x /usr/local/bin/television
```

### Android

Install [Termux](https://termux.dev) and a video/audio player capable of streaming URLs (MPV or VLC work fine):

```sh
pkg install jq fzf curl gawk -y
curl -L "https://raw.githubusercontent.com/khonsaloh/television/master/television" -o television
chmod +x television
```
I recommend [Termux:Widget](https://wiki.termux.com/wiki/Termux:Widget) for convenience and speed.

### Windows

* Download and install [dependencies](#dependencies)
* Download and install [Git Bash](https://git-scm.com/downloads)
* Open Git Bash as Administrator and run:

```sh
git clone https://github.com/khonsaloh/television.git
cd television
mkdir -p "$USERPROFILE/.cache"
cp television "$WINDIR/system32/television"
```

## Uninstall
Just remove `television` from your `$PATH`.

## Contribution

Contributors are welcome—make a pull request to the `dev` branch.
If there is a radio station or TV channel you would like to add, send a request to [TDTChannels](https://github.com/LaQuay/TDTChannels), [iptv-org](https://github.com/iptv-org/iptv), or [Radio Browser](https://www.radio-browser.info).

# Credits

[playlistmanager](https://github.com/jonniek/mpv-playlistmanager): the `playlist_manager` branch.

#### For the stream sources:

- [TDTChannels](https://github.com/LaQuay/TDTChannels)
- [iptv-org](https://github.com/iptv-org/iptv)
- [Radio Browser](https://www.radio-browser.info)

## License

The content of this repository is licensed under the MIT License ([MIT](https://opensource.org/licenses/MIT)).
