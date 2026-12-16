#!/usr/bin/env bash

dep_ck () {
	for dep in "$@"; do
		command -v "$dep" >/dev/null \
			|| { printf '\033[0;31m%s\033[0m\n' "$dep not found. Please install it."; exit 2; }
	done
}
dep_ck "fzf" "curl" "jq" "gawk"

version=2.6.0
main_url="https://iptv-org.github.io/iptv/index.m3u"
menu="fzf -e -i --layout=reverse --cycle --inline-info --border=${BORDER:-sharp}"

# Environment variables
: "${TELE_CONFIG:=${XDG_CONFIG_HOME:-$HOME/.config}/television.conf}"
[ -f "$TELE_CONFIG" ] && . "$TELE_CONFIG"

export favs_file="${XDG_CACHE_HOME:-$HOME/.cache}/television_favs"
mkdir -p "${favs_file%/*}"

# fzf bindings
: "${playvid:=enter}"
: "${detachplayer:=alt-d}"
: "${onlyaudio:=alt-a}"
: "${getlink:=alt-l}"
: "${favschan:=alt-f}"

help() {
	printf '%s\n' "options for ${0##*/}:"
	printf '\033[1;33m%s \033[0m \t%s \n' " -r" "for radio"
	printf '\033[1;33m%s \033[0m \t%s \n' " -d" "for download the m3u file"
	printf '\033[1;33m%s \033[0m \t%s \n' " -e" "for channels focused on spanish language"
	printf '\033[1;33m%s \033[0m \t%s \n' " -f" "to choose from favorites"
	printf '\033[1;33m%s \033[0m \t%s \n' " -E" "to edit the favorites file"
	printf '\033[1;33m%s \033[0m \t%s \n' " -u" "for update this script"
	printf '\033[1;33m%s \033[0m \t%s \n' " -v" "for print version"
	printf '%s\n' "keybinds:"
	printf '%s\t%s\n' " ${playvid}" "for play video"
	printf '%s\t%s\n' " ${detachplayer}" "for detaching player"
	printf '%s\t%s\n' " ${onlyaudio}" "for play only audio"
	printf '%s\t%s\n' " ${getlink}" "for get link"
	printf '%s\t%s\n' " ${favschan}" "for adding channel to favorites"
}

_update () {
	tmp_script="$(mktemp)"
	if curl -sfL "https://raw.githubusercontent.com/khonsaloh/television/master/television" -o "$tmp_script"; then
		if cmp -s "$0" "$tmp_script"; then
			echo "Script is up to date :)"
			rm -f "$tmp_script"
		else
			chmod +x "$tmp_script"
			if mv "$tmp_script" "$0" 2>/dev/null; then
				echo "Script has been updated"
			else
				rm -f "$tmp_script"
				echo "Permission denied. Try running: sudo $0 -u"
			fi
		fi
	else
		rm -f "$tmp_script"
		echo "Connection error"
	fi
	exit 0
}

command -v _hide_win >/dev/null || _hide_win () {
	vent=$(xdotool getactivewindow 2>/dev/null) \
		&& xdotool windowunmap "$vent" 2>/dev/null
	"$@"
	xdotool windowmap "$vent" 2>/dev/null
}

export -f _hide_win
export hide=_hide_win

_open_stream() {
	local title="$1"
	local stream_url="$2"
	if [ -n "$TERMUX_VERSION" ]; then
		termux-open "$stream_url"
	else
		$hide mpv "$stream_url" --really-quiet --force-media-title="$title"
	fi
}

_radio() {
	data=$(curl -sfL -A "Mozilla/5.0" 'https://www.tdtchannels.com/lists/radio.json' \
		| jq -r '.countries[].ambits[].channels[] | select(.options | length > 0) | "\(.name // "N/A")\t\(.options[0].url)"' 2>/dev/null)

	[ -z "$data" ] && { echo "Error getting radio data"; exit 1; }

	while true; do
		selection=$(printf '%s\n' "$data" \
			| $menu --with-nth="1" -d $'\t' --prompt='radio: ')
		[ -z "$selection" ] && { tput cnorm 2>/dev/null; exit 0; }

		IFS=$'\t' read -r chan_name chan_url <<< "$selection"
		_open_stream "$chan_name" "$chan_url"
	done
}

_download_playlist() {
	url=$(curl -Lsf 'https://raw.githubusercontent.com/iptv-org/iptv/master/README.md' \
		| grep -oE 'https://iptv-org\.github\.io/iptv/[^ )">]+\.m3u' \
		| sort -u \
		| $menu --prompt='playlist: ') \
		&& curl -sfL "$url" -O && echo "Downloaded ${url##*/}"
}

_favorites() {
	if [ ! -s "$favs_file" ]; then
		printf '%s\n' "You don't have any favorites yet"
		exit 0
	fi

	while true; do
		selection=$($menu --with-nth="1..-2" < "$favs_file")
		[ -z "$selection" ] && exit 0
		_open_stream "${selection%%  *}" "${selection##* }"
	done
}

_edit_favorites() {
	touch "$favs_file"
	if [ -n "$EDITOR" ]; then
		$EDITOR "$favs_file"
	elif command -v xdg-open >/dev/null; then
		xdg-open "$favs_file"
	else
		vi "$favs_file"
	fi
}

_show_version() {
	printf '%s\t%s\n' "${0##*/} ${version}" "powered by https://github.com/khonsaloh/television"
}

_tdt_channels () {
	data=$(curl -Lsf -A "Mozilla/5.0" 'https://www.tdtchannels.com/lists/tv.json' \
		| jq -r '.countries[].ambits[].channels[] | select(.options | length > 0) | "\(.name // "N/A")\t\(.options[0].url)"' 2>/dev/null)

	[ -z "$data" ] && { echo "Error getting TDTChannels data"; exit 1; }

	while true; do
		selection=$(printf '%s\n' "$data" \
			| $menu --delimiter=$'\t' --with-nth="1" --prompt='TDT: ')
		[ -z "$selection" ] && exit 0

		IFS=$'\t' read -r chan_name chan_url <<< "$selection"
		_open_stream "$chan_name" "$chan_url"
	done
}

case "$1" in
	-h|--help)
		help
		exit 0
		;;
	-r)
		_radio
		exit 0
		;;
	-d)
		_download_playlist
		exit 0
		;;
	-f)
		_favorites
		exit 0
		;;
	-E)
		_edit_favorites
		exit 0
		;;
	-v)
		_show_version
		exit 0
		;;
	-e)
		_tdt_channels
		exit 0
		;;
	-u)
		_update
		;;
	-*)
		printf '%s\n' "Unknown option: $1"
		help
		exit 1
		;;
esac

# Cache handling (cross-platform: Linux, Termux, macOS)
cache_dir="${XDG_CACHE_HOME:-$HOME/.cache}"
mkdir -p "$cache_dir"
channel_file="$cache_dir/television_index.m3u"

need_download=0
if [ ! -s "$channel_file" ]; then
	need_download=1
else
	# Portable file mtime check via gawk
	file_age=$(gawk -v f="$channel_file" 'BEGIN {
		cmd = "stat -c %Y \"" f "\" 2>/dev/null || stat -f %m \"" f "\" 2>/dev/null"
		cmd | getline mtime
		close(cmd)
		print systime() - mtime
	}')
	[ "${file_age:-999999}" -gt 86400 ] && need_download=1
fi

if [ "$need_download" -eq 1 ]; then
	printf '%s\n' "Updating channel list..."
	if ! curl "$main_url" --compressed -o "$channel_file" -sfL; then
		if [ ! -s "$channel_file" ]; then
			printf '%s\n' "It seems you don't have an internet connection"
			exit 1
		fi
	fi
fi

CHANNELS=$(gawk -v max="${COLUMN_SIZE:-80}" '
/^#EXTINF:/ {
	group = "N/A"
	country = "N/A"
	if (match($0, /group-title="([^"]*)"/, g) && g[1] != "") group = g[1]
	if (match($0, /tvg-id="[^"]*\.([a-zA-Z]{2})(@[^"]*)?"/, c)) country = toupper(c[1])
	
	# Extract channel name after the last comma
	idx = index($0, ",")
	raw_name = (idx > 0) ? substr($0, idx + 1) : "Unknown"
	gsub(/^[ \t]+|[ \t\r\n]+$/, "", raw_name)

	name = substr(raw_name, 1, int(max/3))
	category = substr(group, 1, int(max/6))
	next
}
/^http/ {
	gsub(/[\r\n]+$/, "", $0)
	if (name != "") {
		printf "%s\t| %s\t| %s\t %s\n", name, category, country, $0
		name = ""
	}
}' "$channel_file" | column -t -s $'\t')

command -v _playvid >/dev/null || _playvid() {
	printf '%s\n' "Fetching channel..."
	if [ -n "$TERMUX_VERSION" ]; then
		termux-open "${*##* }"
	else
		$hide mpv "${*##* }" --really-quiet --force-media-title="${*%%  *}"
	fi
}

command -v _detachplayer >/dev/null || _detachplayer() {
	printf '%s\n' "Fetching channel..."
	{ setsid -f mpv "${*##* }" --really-quiet --force-media-title="${*%%  *}" >/dev/null 2>&1 & }
}

command -v _onlyaudio >/dev/null || _onlyaudio() {
	printf '%s\n' "Fetching channel..."
	tput civis 2>/dev/null
	printf '%s\n' "${*%%  *}"
	mpv "${*##* }" --no-video --really-quiet --force-media-title="${*%%  *}"
	tput cnorm 2>/dev/null
}

_getlink() {
	echo "${*##* }"
	command -v notify-send >/dev/null && notify-send "Stream URL" "${*##* }"
}

_favchannels () {
	echo "$@" >> "$favs_file"
}

_colorize() {
	local string
	string="${1//\[/\\033\[0;32m\[}"
	string="${string//\]/\]\\033\[0m}"
	printf '%b\n' "${string}"
}

HEADER_TV="$(_colorize "[${playvid}] Play channel [Escape] Exit
[${detachplayer^^}] Detach player [${onlyaudio^^}] Only audio [${getlink^^}] Get link [${favschan^^}] Favorite")

"

export -f _playvid _onlyaudio _getlink _favchannels _detachplayer
SHELL="$(command -v bash)"
printf '%s\n' "${CHANNELS}" | $menu --with-nth="1..-2" \
	--bind "$playvid:execute(_playvid {})" \
	--bind "$onlyaudio:execute(_onlyaudio {})" \
	--bind "$getlink:execute(_getlink {})" \
	--bind "$detachplayer:execute(_detachplayer {})" \
	--bind "$favschan:execute(_favchannels {})" \
	--prompt "Search: " \
	--header="${HEADER_TV}" -q "${*:-}"
