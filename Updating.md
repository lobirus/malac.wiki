# Updating

*How malac checks for and installs new releases without interrupting running agents.*

```bash
malac update           # install the latest release
malac update --check   # only check
```

## Safe while agents run

An update downloads the release archive for your machine, verifies it against the release's `SHA256SUMS`, unpacks it next to the installed binaries, and moves the new `malac-control` and `malac` into place with an atomic rename. A rename never disturbs a running process, so:

- running sessions and their subagents keep the version they started with,
- new sessions use the new version,
- `malac-control` is replaced first, so a malac that starts in the middle finds a control service at least as new as itself.

A lock file keeps two malac processes from updating the same directory at once.

After an update, `malac update` says so:

```text
updated to malac 0.2.0. Running sessions keep their version until you restart them.
```

## Update checks

malac looks for a newer release in the background, at most once a day, and shows when one is available: in the terminal UI's status line and in the web UI. The check reads the latest release's `SHA256SUMS` from GitHub, and its result is cached in `~/.malac/update.json`.

```toml
[update]
check = true    # look for new releases (default)
auto = false    # install them automatically (default: off)
```

With `auto = true`, a new release is installed as soon as it is found. Running sessions still keep their version.

You can also ask: "is there a newer malac? install it". See [Configure malac by asking](Configure-malac-by-asking).

## Installs that cannot update themselves

`malac update` replaces the binaries in place, so it needs a writable install directory and a release for your platform.

| Installed with | Update with |
|---|---|
| The install script, a release archive (`~/.local/bin` or any writable directory) | `malac update` |
| Homebrew | `brew upgrade lobirus/malac/malac` |
| The macOS `.pkg` (`/usr/local/bin`, not writable) | The new installer from the [releases page](https://github.com/lobirus/malac/releases/latest), or `sudo malac update` |
| A platform without release builds | A source build: `MALAC_FROM_SOURCE=1` with the install script |

malac detects which case applies and tells you what to run.

## Mirrors

`MALAC_RELEASES` points both the update check and the installer at another release base URL, for example an internal mirror that has the same layout as GitHub releases (`<base>/latest/download/SHA256SUMS`).
