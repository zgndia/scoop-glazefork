# scoop-glazefork

Scoop bucket for `zgndia`'s unofficial forks [GlazeFork](https://github.com/zgndia/glazefork) and [ZeFork](https://github.com/zgndia/zefork) (based on upstream [`glzr-io/glazewm`](https://github.com/glzr-io/glazewm) and [`glzr-io/zebar`](https://github.com/glzr-io/zebar)).

## Install

```powershell
scoop bucket add glazefork https://github.com/zgndia/scoop-glazefork
scoop install glazefork/glazefork glazefork/zefork
```

Or install either package individually (`scoop install glazefork/glazefork` or `scoop install glazefork/zefork`).

## Update

```powershell
glazefork command wm-exit
scoop update glazefork/glazefork glazefork/zefork
```

## Notes

- Existing `%USERPROFILE%\.glzr\` configs work as-is as automatic fallbacks to `%USERPROFILE%\.glazefork\` and `%USERPROFILE%\.zefork\`.
- These manifests point to unsigned Windows builds published under `zgndia/glazefork` and `zgndia/zefork` with `SHA256SUMS.txt` checksums.
- Not affiliated with or endorsed by Glzr Software Pte. Ltd.
