# uboot-imx-adv

U-Boot for Advantech i.MX boards. This repository is the base
for new Advantech development on top of the NXP i.MX U-Boot.

## Branches

| Branch | Description |
|---|---|
| `lf_v2026.04` | NXP `lf_v2026.04`, imported unchanged (default branch) |
| `adv_v<version>` | Advantech BSP branch created from the current NXP `lf_v2026.04` commit |
| `main` | This README only |

## Origin

| Item | Value |
|---|---|
| Upstream | https://github.com/nxp-imx/uboot-imx |
| Released BSP sources | https://github.com/ADVANTECH-Corp/uboot-imx |
| Base branch | `lf_v2026.04` |

## Release branch SOP

Create every Advantech branch from the current NXP `lf_v2026.04` branch.
The branch naming convention is `adv_v<version>`.
Release tags use the U-Boot release format `v<release-version>`; for
example, `v2026.06`.

Example: create `adv_v2026.06_6.18.20_2.0.0`.

```bash
cd uboot-imx

git remote add adv https://github.com/ADVANTECH-Corp/uboot-imx-adv.git

git fetch origin lf_v2026.04

git branch adv_v2026.06_6.18.20_2.0.0 origin/lf_v2026.04

git push --set-upstream adv adv_v2026.06_6.18.20_2.0.0

git tag -a v2026.06 \
  -m "Advantech v2026.06 6.18.20-2.0.0"

git push adv refs/tags/v2026.06
```

## Contributing

Commit messages follow the seven rules of a good commit message and
carry a `Signed-off-by` line. One commit covers one function.

## License

GPL-2.0+, as for U-Boot. See `Licenses/` and `LICENSE.txt` on the `lf_v2026.04` branch.
