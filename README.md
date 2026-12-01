# uboot-imx-adv

U-Boot for Advantech i.MX boards. This repository is the base
for new Advantech development on top of the NXP i.MX U-Boot.

## Branches

| Branch | Description |
|---|---|
| `lf_v2026.04` | NXP `lf_v2026.04`, imported unchanged (default branch) |
| `adv_v<version>` | Advantech BSP branch created from the matching NXP release tag |
| `main` | This README only |

## Origin

| Item | Value |
|---|---|
| Upstream | https://github.com/nxp-imx/uboot-imx |
| Released BSP sources | https://github.com/ADVANTECH-Corp/uboot-imx |
| Source branch | `lf_v2026.04` |
| Release base | Matching NXP release tag |

## Release branch SOP

Create every Advantech branch from the matching NXP release tag. Before
creating the branch, verify that the tag points to the `SRCREV` in the
matching `meta-imx-bsp` U-Boot recipe. The branch naming convention is
`adv_v<version>`.
Release tags keep the NXP BSP format; for example, `lf-6.18.20-2.0.0`.

Example: create `adv_v2026.06_6.18.20_2.0.0`.

```bash
cd uboot-imx

git remote add adv https://github.com/ADVANTECH-Corp/uboot-imx-adv.git

git branch adv_v2026.06_6.18.20_2.0.0 lf-6.18.20-2.0.0

git push --set-upstream adv adv_v2026.06_6.18.20_2.0.0

git push adv refs/tags/lf-6.18.20-2.0.0
```

## Contributing

Commit messages follow the seven rules of a good commit message and
carry a `Signed-off-by` line. One commit covers one function.

## License

GPL-2.0+, as for U-Boot. See `Licenses/` and `LICENSE.txt` on the `lf_v2026.04` branch.
