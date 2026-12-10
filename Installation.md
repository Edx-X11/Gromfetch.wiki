# Installation

## Windows 10 / 11

### One click

1. Download [`gromfetch-windows-x86_64.zip`](https://github.com/Edx-X11/Gromfetch/releases/latest/download/gromfetch-windows-x86_64.zip)
2. Unzip it
3. Double-click **`install.cmd`**

No admin rights needed. See [[Windows Terminal]] for exactly what it changes.

> Windows may say *"Windows protected your PC"* because the files aren't code-signed. Click **More info → Run anyway** if you trust the release.

### One line in PowerShell

```powershell
irm https://github.com/Edx-X11/Gromfetch/releases/latest/download/install.ps1 | iex
```

### Just the program

Download [`gromfetch-windows-x86_64.exe`](https://github.com/Edx-X11/Gromfetch/releases/latest/download/gromfetch-windows-x86_64.exe), rename it to `gromfetch.exe` if you like, and run it from a terminal.

## Linux

The release binary is static, so it runs on any 64-bit distro:

```bash
curl -LO https://github.com/Edx-X11/Gromfetch/releases/latest/download/gromfetch-linux-x86_64.tar.gz
tar -xzf gromfetch-linux-x86_64.tar.gz
sudo install -m755 gromfetch /usr/local/bin/gromfetch
gromfetch
```

The GPU line needs `lspci`, from the `pciutils` package.

### Show it in every terminal

```bash
echo 'command -v gromfetch >/dev/null && gromfetch' >> ~/.bashrc   # bash
echo 'command -v gromfetch >/dev/null && gromfetch' >> ~/.zshrc    # zsh
echo 'command -q gromfetch; and gromfetch' >> ~/.config/fish/config.fish   # fish
```

### Uninstall

```bash
sudo rm /usr/local/bin/gromfetch
```
and remove the line from your shell config.

## Arch Linux with E_DX's install script

[E_DX's Arch Install Script](https://github.com/Edx-X11/E_DX-s-Arch-install-Script) builds gromfetch and sets it to run in every terminal automatically.

## From source

See [[Building from Source]].
