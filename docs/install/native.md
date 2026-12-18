# Native install on Arch Linux

The desktop build uses your host Pacman database. Polkit authorises Pacman changes, and yay or paru
handles AUR packages.

## From the AUR (recommended)

```bash
yay -S archstore-git
archstore
```

Or build it by hand:

```bash
git clone https://aur.archlinux.org/archstore-git.git
cd archstore-git
makepkg -si
```

## What gets installed

The `archstore-git` package depends on `python`, `python-fastapi`, `uvicorn`, `python-httpx`,
`python-aiosqlite`, `python-pydantic`, `xdg-utils`, `polkit` and `pacman-contrib`. `yay` or `paru` is
optional and is needed only for AUR packages. Building needs `git`, `nodejs` and `npm`.

The package installs a launcher (`archstore`), a desktop entry and an icon. The launcher starts the
local backend and opens the interface in your browser.

!!! note "AUR packages are not reviewed"
    Anyone can publish to the AUR. Read the PKGBUILD, or at least the [scanner result](../scanner.md),
    before installing. AURHub helps with that, but it does not make an AUR package safe.

## Requirements

- Arch Linux, `x86_64`
- A working Pacman database
- Polkit running, so package changes can be authorised
