# i3conf

Personal i3wm configuration, synced with the current Arch Linux setup.

Tested with:

- i3 **4.25.1**
- i3blocks (config in `i3blocks/`)
- Arch Linux

## Contents

```
i3config              -> ~/.config/i3/config
i3blocks/i3blocks.conf -> ~/.config/i3blocks/config
i3blocks/scripts/      -> ~/.config/i3blocks/scripts/  (only used blocks)
.bashrc                -> ~/.bashrc
```

> `i3status.conf` was removed: the bar now uses **i3blocks**
> (`status_command i3blocks` in `i3config`).

## Install

Clone the repo and symlink the files (keeps the repo as the source of truth):

```bash
git clone https://github.com/4REeSTt/i3conf.git
cd i3conf

mkdir -p ~/.config/i3 ~/.config/i3blocks
ln -sf "$PWD/i3config"                ~/.config/i3/config
ln -sf "$PWD/i3blocks/i3blocks.conf"  ~/.config/i3blocks/config
ln -sfn "$PWD/i3blocks/scripts"       ~/.config/i3blocks/scripts
ln -sf "$PWD/.bashrc"                 ~/.bashrc

i3-msg restart        # or log out / log in
```

If you prefer copies instead of symlinks, just `cp` the same files.

## Dependencies

Packages used by keybindings / autostart (install what you need):

```bash
sudo pacman -S i3-wm i3blocks i3lock xss-lock dex kitty dmenu rofi \
               feh maim xclip autorandr network-manager-applet \
               keepassxc firefox telegram-desktop discord steam \
               solaar fastfetch
```

Notes:

- The config starts `compton` for compositing. On current Arch it is usually
  replaced by **picom**; either install `compton` (AUR/legacy) or change the
  `exec --no-startup-id compton` line to `exec --no-startup-id picom`.
- `screenshoot.sh`, `~/.screenlayout/screenlayout.sh` and `~/Images/Login.png`
  are personal helper files referenced by the config and are not part of this
  repo.
- Volume keys use `pactl` (package `libpulse` / PipeWire's `pulseaudio` compat).
