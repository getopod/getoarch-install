# getoarch network installer

Installs **getoarch** (Arch Linux + a monochrome JWM desktop) from any Arch Linux live ISO.

1. Boot the official Arch Linux ISO (https://archlinux.org/download/).
2. Get online (`iwctl` for Wi-Fi; wired works automatically).
3. Run:

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/getopod/getoarch-install/main/install)
```

The installer asks which disk (or which existing partitions, for dual boot),
a username and password, and optionally a GitHub user for SSH keys and a
Tailscale auth key.

Everything here is published automatically by CI from the private build repo:
`install` (bootstrap), `getoarch-netinstall.tar.zst` (installer, themes,
dotfiles, package lists), its `.sha256`, and `ARCHIVE_DATE` (the Arch package
snapshot the install is pinned to).