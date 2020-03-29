## From AUR
#### yay
```
yay -S rofi-keepassxc
```
#### makepkg
```
https://aur.archlinux.org/rofi-keepassxc.git
cd rofi-keepassxc
makepkg -si
```
Also avaible rofi-keepassxc-git.

## From source
### Dependencies
Package | Description
:--- | :---
rofi | application menu, dmenu replacement
keepassxc | open-source password manager
zsh | alternative shell and interpreter
xclip | CLI to the X11 clipboard

### Install dependencies
#### Arch Linux
```
sudo pacman -S --needed rofi keepassxc zsh xclip
```
#### Debian/Ubuntu
```
sudo apt install rofi keepassxc zsh xclip
```
#### Fedora
```
sudo dnf install rofi keepassxc zsh xclip
```
#### openSUSE
```
sudo zypper in rofi keepassxc zsh xclip
```
### Install rofi-keepassxc
```
git clone https://github.com/samedamci/rofi-keepassxc
cd rofi-keepassxc
sudo install -Dm755 "rofi-keepassxc" "/usr/share/bin/rofi-keepassxc"
```