[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue.svg)](LICENSE) [![Validate](https://github.com/zgndia/scoop-glazefork/actions/workflows/validate.yml/badge.svg)](https://github.com/zgndia/scoop-glazefork/actions/workflows/validate.yml) ![Platform](https://img.shields.io/badge/platform-Windows%20x64%20%2F%20ARM64-blue)

# scoop-glazefork

> Scoop bucket for GlazeFork and ZeFork on Windows.

Installs and updates [GlazeFork](https://github.com/zgndia/glazefork) and [ZeFork](https://github.com/zgndia/zefork) via [Scoop](https://scoop.sh) on Windows (x64 and ARM64). Both packages are unofficial forks of [glzr-io/glazewm](https://github.com/glzr-io/glazewm) and [glzr-io/zebar](https://github.com/glzr-io/zebar), maintained independently from Glzr Software Pte. Ltd.

## Packages

| Package | Manifest | Shims & Shortcut | Architectures |
| :--- | :--- | :--- | :---: |
| [GlazeFork](https://github.com/zgndia/glazefork) — GlazeWM fork with animations and native Direct2D borders | [`glazefork.json`](bucket/glazefork.json) | `glazefork`, `glazefork-cli`, Start Menu `GlazeFork` | x64, ARM64 |
| [ZeFork](https://github.com/zgndia/zefork) — Zebar fork with native Windows CPU/GPU stats and starter bar | [`zefork.json`](bucket/zefork.json) | `zefork`, Start Menu `ZeFork` | x64, ARM64 |

### Prerequisites

- Windows (x64 or ARM64) with [Scoop](https://scoop.sh) installed.

### Installation

```powershell
scoop bucket add glazefork https://github.com/zgndia/scoop-glazefork
scoop install glazefork/glazefork glazefork/zefork
```

To install only one package, run `scoop install glazefork/glazefork` or `scoop install glazefork/zefork`.

### Updating

```powershell
glazefork command wm-exit
scoop update glazefork/glazefork glazefork/zefork
```

## What to expect

**Config fallback.** Existing `%USERPROFILE%\.glzr\glazewm\config.yaml` and `%USERPROFILE%\.glzr\zebar\` configs work as-is as automatic fallbacks to `%USERPROFILE%\.glazefork\config.yaml` and `%USERPROFILE%\.zefork\`.

**Watcher placement.** `glazefork-watcher.exe` must stay alongside `glazefork.exe`; Scoop keeps them together inside the package directory automatically.

**Automated updates.** [Excavator](.github/workflows/excavator.yml) checks `zgndia/glazefork` and `zgndia/zefork` every 6 hours for new releases, and [manifest validation](.github/workflows/validate.yml) verifies required fields, `64bit`/`arm64` entries, and SHA-256 hashes on every push and pull request.

### Limits

- **Unsigned Windows builds:** Manifests download unsigned Windows binaries from `zgndia/glazefork` and `zgndia/zefork`, verified by Scoop against each release's `SHA256SUMS.txt` SHA-256 checksums.
- **Stop GlazeFork before updating:** Run `glazefork command wm-exit` before `scoop update` so locked binaries do not block the upgrade.
- **Windows only:** Manifests cover `64bit` (x64) and `arm64` Windows builds only.
- **Unofficial forks:** Not affiliated with or endorsed by Glzr Software Pte. Ltd.

## License

This Scoop bucket is released into the public domain under [The Unlicense](LICENSE). The packaged applications ([GlazeFork](https://github.com/zgndia/glazefork) and [ZeFork](https://github.com/zgndia/zefork)) are licensed separately under `GPL-3.0-only` as declared in their manifests.

---

Built by **zgndia**
