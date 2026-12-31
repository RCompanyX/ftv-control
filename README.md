# ftv

Control your Amazon Fire TV from the terminal via ADB.

`ftv` is a single Python script that wraps `adb` commands to provide a clean,
git-style CLI for navigating the Fire TV UI, managing apps, capturing
screenshots, and more — all from your Mac or Linux terminal over WiFi.

## Features

- Remote control: directional, OK, back, home, menu
- Media keys: play/pause, seek, next/prev, volume
- Type text from your keyboard
- Power on/off/sleep/wake
- Take screenshots to your Desktop (or custom path)
- Install, uninstall, list, and launch apps (APK sideloading supported)
- Stream local video files to VLC on the Fire TV (no storage used on device)
- Auto-reconnect: re-establishes the ADB connection if it drops
- No dependencies beyond Python 3 and `adb` (Android Platform Tools)
- Config stored in `~/.config/ftv/config.json` (no shell profile pollution)

## Requirements

- [`adb`](https://developer.android.com/tools/releases/platform-tools) (Android Platform Tools)
- An Amazon Fire TV (Stick / Cube / Edition TV) with **ADB Debugging** enabled
- Both devices on the **same WiFi network**
- Python 3.7+

## Installation

1. Place the `ftv` script in a directory on your `PATH` (e.g. `~/bin`):

   ```sh
   mkdir -p ~/bin
   cp ftv ~/bin/ftv
   chmod +x ~/bin/ftv
   ```

2. Add `~/bin` to your `PATH` (in `~/.zshrc` or `~/.bashrc`):

   ```sh
   export PATH="$HOME/bin:$PATH"
   ```

3. Reload your shell:

   ```sh
   source ~/.zshrc   # or source ~/.bashrc
   ```

4. Verify:

   ```sh
   ftv help
   ```

### Installing adb (macOS with Homebrew)

```sh
brew install --cask android-platform-tools
```

## Fire TV setup

These steps are performed with the Fire TV remote.

1. Go to **Settings → My Fire TV** (or *Device / System*).
2. Open **About** and press **7 times** on *Build number* until
   "You are now a developer" appears.
3. Go back; **Developer Options** now appears — open it.
4. Enable **ADB Debugging**.
5. Enable **Install unknown apps** (required for sideloading APKs).
6. On a Fire TV Stick, also enable **Network ADB** (sometimes called
   *Debug over network*) in the same Developer Options screen.
7. Get the Fire TV's IP: **Settings → Network → About** → note the IPv4 address.

## Configuration

Store your Fire TV's IP once (persists across sessions):

```sh
ftv set-ip 192.0.2.10
```

Then connect for the first time:

```sh
ftv connect
```

> On the first connection, the Fire TV shows an **"Allow USB debugging?"**
> dialog. Select **"Always allow from this computer"** and confirm with OK.

Check the connection:

```sh
ftv status
```

### Multiple devices

`ftv` can store several Fire TVs, each with an alias. The first one you add
becomes the default.

```sh
ftv add bedroom 192.0.2.10
ftv add living  192.0.2.11
ftv devices               # list (bedroom is the default, marked with *)
ftv use living            # switch the default
ftv rm bedroom            # remove a device
```

Run any command on a specific device by prefixing its alias:

```sh
ftv bedroom up
ftv living launch com.example.app
ftv living stream ~/Videos/movie.mkv
```

Without a prefix, commands go to the default device:

```sh
ftv up                    # uses the default
```

## Usage

```
ftv <subcommand> [arguments]
```

### Devices

| Command | Description |
|---------|-------------|
| `ftv add <alias> <IP>` | Add (or update) a Fire TV |
| `ftv devices` | List configured devices (`*` marks the default) |
| `ftv use <alias>` | Set the default device |
| `ftv rm <alias>` | Remove a device |
| `ftv <alias> <command>` | Run any command on a specific device |

### Connection

| Command | Description |
|---------|-------------|
| `ftv connect` | Connect to the default Fire TV |
| `ftv disconnect` | Disconnect |
| `ftv status` | Show connection status (`adb devices -l`) |
| `ftv set-ip <IP>` | Set the default device's IP |
| `ftv ip` | Show the default device's IP |

### Navigation (remote control)

| Command | Description |
|---------|-------------|
| `ftv up` / `down` / `left` / `right` | D-pad directions |
| `ftv ok` | Center / OK button |
| `ftv back` | Back |
| `ftv home` | Home |
| `ftv menu` | Menu |

Key commands (navigation, media, `enter`, `del`, `toggle`) can be chained:

```sh
ftv down down ok
```

### Media

| Command | Description |
|---------|-------------|
| `ftv play` | Play / pause |
| `ftv fwd` | Fast forward |
| `ftv rew` | Rewind |
| `ftv next` | Next track |
| `ftv prev` | Previous track |
| `ftv volup` | Volume up |
| `ftv voldown` | Volume down |
| `ftv mute` | Mute |

### Keyboard

| Command | Description |
|---------|-------------|
| `ftv type "<text>"` | Type text (ASCII only: Android's `input text` rejects accents and emoji) |
| `ftv enter` | Enter |
| `ftv del` | Delete |

### Power

| Command | Description |
|---------|-------------|
| `ftv on` | Wake up |
| `ftv off` | Sleep |
| `ftv toggle` | Toggle power |

### Screenshot

| Command | Description |
|---------|-------------|
| `ftv screenshot [path]` | Capture the screen (defaults to `~/Desktop/firetv_<timestamp>.png`) |

### Apps

| Command | Description |
|---------|-------------|
| `ftv launch <package>` | Open an app by package name |
| `ftv list [--third]` | List installed apps (`--third` for third-party only) |
| `ftv install <apk>` | Install an APK |
| `ftv reinstall <apk>` | Reinstall an APK, keeping data |
| `ftv uninstall <package>` | Uninstall an app |

### Streaming

| Command | Description |
|---------|-------------|
| `ftv stream <video-file> [port]` | Stream a local video file to VLC on the Fire TV |

`ftv stream` starts a temporary HTTP server on your machine and opens the file
in VLC on the Fire TV, so the video plays over the network without copying it
to the device's limited storage. VLC must be installed on the Fire TV. Stop the
server with `Ctrl+C` when you're done watching.

The server listens on the Fire TV-facing LAN address and uses an unguessable,
temporary URL. If port `8765` is already in use, choose another port:

```sh
ftv stream ~/Videos/video.mkv 8766
```

### Other

| Command | Description |
|---------|-------------|
| `ftv help` | Show help |

## Examples

Open an app on the Fire TV by its package name:

```sh
ftv launch com.example.app
```

Find the package name of an installed app:

```sh
ftv list --third | grep example
```

Install an APK from your Mac:

```sh
ftv install ~/Downloads/app.apk
```

Type a search query on the Fire TV:

```sh
ftv type "documentaries"
ftv enter
```

Take a screenshot to a custom location:

```sh
ftv screenshot ~/Pictures/firetv.png
```

## Auto-reconnect

If a command is run while the ADB connection has dropped, `ftv` automatically
attempts to reconnect before sending the command — so you don't need to run
`ftv connect` manually after the Fire TV reboots or the WiFi blips.

## Testing

Run the dependency-free unit tests with:

```sh
python3 -m unittest discover -s tests -v
```

To test a connected Fire TV manually, copy the repository script to its live
location and run a subcommand such as `ftv status`.

## Notes

- If your Fire TV's IP changes (e.g. due to DHCP), update it with
  `ftv set-ip <new-IP>`, or `ftv <alias> set-ip <new-IP>` for a device other
  than the default.
- For playing local video files, use `ftv stream` (requires VLC on the Fire TV).
- `ftv launch` tries `monkey` first, with the LAUNCHER and LEANBACK_LAUNCHER
  (TV) categories; if the app exposes neither, it resolves the app's MAIN
  activity and launches it via `am start`.

## License

[MIT](LICENSE)

## Trademarks

Amazon, Fire TV, Fire OS, and Android are trademarks of their respective
owners. VLC is a trademark of the VideoLAN organization. This project is not
affiliated with, endorsed by, or sponsored by any of these trademark holders.
