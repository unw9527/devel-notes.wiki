## OS Installation
### Rufus
* Large FAT32, 32kB (should be the default value).

### Disk partition
* Set up disk partition **before** entering USB boot.

### Boot
* Disable "Security Boot" in BIOS. 
* In the boot options, move your USB drive to the top.
* Choose the minimal installation. Do not choose the classical one as it will download many useless apps.

## Software and Packages
Software list:
* tweaks
* vim
* git
* disk usage analysis
* clash
* sogou pinyin
* flameshot (screenshot)
* Diodon (clipboard manager)
* VLC (media player)
* Libreoffice
* texlive

### Clash
`clash-for-windows x86 Linux` should work. 

### Sogou Pinyin 
1. Download the deb file from Sogou and then `sudo dpkg -i sogoupinyin_<VERSION>_amd64.deb`.
2. In `Setting/Region and language/Manage or Remove install languages`, change the input source from `ibus` to `fcitx4`.
3. **Important**: download dependencies by `sudo apt install libqt5qml5 libqt5quick5 libqt5quickwidgets5 qml-module-qtquick2 && apt install libgsettings-qt1`. May need to reboot to make an effect.

### flameshot
This software has bugs when your screen resolution is not FHD. But overall, it is good. Add a custom shortcut in the keyboard setting using the command `flameshot gui` to enable the screenshot shortcut.

### Libreoffice
The menu font might be extremely small after a fresh installation. Run
```bash
sudo apt install libreoffice-gtk3
sudo apt purge libreoffice-gtk2 libreoffice-gtk
```
to fix it.