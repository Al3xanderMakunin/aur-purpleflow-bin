# purpleflow-bin

Source of the [`purpleflow-bin`](https://aur.archlinux.org/packages/purpleflow-bin) AUR package for [PurpleFlow](https://github.com/PurpleSchool/purpleflow).

`.github/workflows/update.yml` runs every 3 hours. When upstream publishes a new release, it bumps `pkgver`, updates checksums, builds the package with `makepkg` in an Arch container and pushes `PKGBUILD` and `.SRCINFO` to the AUR. A push to `main` that changes `PKGBUILD` (for example a `pkgrel` bump or new dependencies) is synced to the AUR the same way.

The workflow needs the `AUR_SSH_PRIVATE_KEY` secret: a passphrase-less key used only by CI and registered in the AUR account.

## Install

```sh
yay -S purpleflow-bin
```
