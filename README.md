# scoop-glzr

Scoop bucket for `zgndia`'s unofficial forks of [GlazeWM](https://github.com/zgndia/glazewm) and [Zebar](https://github.com/zgndia/zebar) (based on upstream [`glzr-io/glazewm`](https://github.com/glzr-io/glazewm) and [`glzr-io/zebar`](https://github.com/glzr-io/zebar)).

## Install

```powershell
scoop bucket add glzr https://github.com/zgndia/scoop-glzr
scoop install glzr/glazewm glzr/zebar
```

Or install either package individually (`scoop install glzr/glazewm` or `scoop install glzr/zebar`).

## Update

```powershell
glazewm command wm-exit
scoop update glzr/glazewm glzr/zebar
```

## Notes

- Existing `%USERPROFILE%\.glzr\` configs work as-is.
- These manifests point to unsigned Windows builds published under `zgndia/glazewm` and `zgndia/zebar` with `SHA256SUMS.txt` checksums.
- Not affiliated with or endorsed by Glzr Software Pte. Ltd.
