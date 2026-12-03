# arch-setup

Personal Arch Linux setup for a **niri** (Wayland) desktop: packages, dotfiles, themes, scripts and a few opinionated system tweaks, all in one place.

Tested on a fresh Arch install with a normal user in the `wheel` group.

## What's inside

| Path | Contents |
| --- | --- |
| `install.sh` | Full installer: packages (pacman + AUR via yay), then calls `config.sh` |
| `config.sh` | User-level setup: copies dotfiles, wallpapers, themes and writes shell configs |
| `gdrive.sh` | Optional Google Drive setup (rclone mount, Thunar, Waybar module) |
| `vbox.sh` | VirtualBox guest additions and shared-folder group setup |
| `niri/` | `niri` compositor config + wallpaper helper |
| `waybar/` | Waybar config, style and window module |
| `alacritty/`, `fuzzel/`, `mako/`, `wlogout/`, `Thunar/`, `qt5ct/`, `qt6ct/` | Application configs |
| `fish/functions/` | Fish functions |
| `scripts/` | Helper scripts installed to `~/.local/bin` (archive, extract, media convert, wallpapers, Drive status) |
| `themes/`, `wallpaper/`, `grub/`, `lightdm/` | Themes, wallpapers and boot/greeter assets |
| `guide.txt` | Notes for manual steps (GRUB theme, Plymouth splash, portals) |

## Install

```bash
git clone https://github.com/shuvroce/arch-setup.git
cd arch-setup
./install.sh
```

The script will:

1. Refresh the package database and install the pacman packages.
2. Build and install `yay` if it is missing, then install the AUR packages.
3. Run `config.sh` to deploy the dotfiles and settings.
4. Ask whether to set up Google Drive (`gdrive.sh`).

Run it as your **normal user** (it uses `sudo` where needed), not as root.

At the end, **reboot**.

### Just the configs

If the packages are already installed, you can only re-apply the user configuration:

```bash
./config.sh
```

This is safe to re-run: existing `config.fish` is backed up before being replaced, and `.bashrc` entries are only appended once.

### Optional extras

```bash
./gdrive.sh   # Google Drive via rclone (browser sign-in required)
./vbox.sh     # VirtualBox guest additions + vboxsf group
```

## Manual steps

Some things are intentionally left manual (GRUB theme, Plymouth boot splash, portal config, etc.). See [`guide.txt`](guide.txt) for the commands.

## Notes

- `config.sh` rewrites `~/.config/fish/config.fish` and appends Flatpak/local-bin paths to `~/.bashrc`.
- Hardcoded `/home/mark` paths in the copied configs are replaced with your `$HOME` automatically.
- Wallpapers are copied to `~/Pictures/Wallpapers`.
- The `themes/*.zip` archives are extracted to `/usr/share/themes`.
