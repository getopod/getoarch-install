# getoarch network installer + package repo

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

## What's here

* `install` - the bootstrap; `getoarch-netinstall.tar.zst` (+ `.sha256`) - the
  installer, package lists and repo signing key; `ARCHIVE_DATE` - the Arch
  package snapshot installs are pinned to.
* The **[`repo` release](https://github.com/getopod/getoarch-install/releases/tag/repo)**
  is getoarch's signed pacman repository: the desktop itself (`getoarch-base`,
  `getoarch-desktop`, `jwm-geto`, `getoarch-stremio`, `getoarch-keyring`) and
  pinned builds of AUR apps (VS Code, Stremio Enhanced, Electron 45, i3lock-color,
  yay). Installed systems use it as

  ```ini
  [getoarch]
  SigLevel = Required
  Server = https://github.com/getopod/getoarch-install/releases/download/repo
  ```

  so `sudo pacman -Syu` keeps the desktop up to date. Signing key:
  `42EA AE97 8113 708F FCEA  23B1 78AC A037 ABD9 DA0F` (getoarch repo).

Published from the private build repo.
