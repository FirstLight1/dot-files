# Linux dotfiles

My terminal, editor and file opener preferences. This is a collection of individual configs you can inspect and adopt separately.

```sh
git clone --recurse-submodules https://github.com/FirstLight1/dot-files.git
cd dot-files
```

| Component | File | Try it |
| --- | --- | --- |
| Kitty | [kitty.conf](kitty/kitty.conf) | `kitty --config "$PWD/kitty/kitty.conf"` |
| Neovim | [nvim-config](https://github.com/FirstLight1/nvim-config) | Follow its separate profile instructions |
| Ranger | [rifle.conf](ranger/rifle.conf) | Review the commands that open each file type before copying selected rules |

If `nvim/` is empty, run `git submodule update --init --recursive`. Back up your existing configuration before installing anything under `~/.config`.
