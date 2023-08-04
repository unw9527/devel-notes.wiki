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
* gcc
* ddc Control (in Snap Store; for adjusting external monitor brightness)

### Clash
`clash-for-windows x86 Linux` should work. 

### Sogou Pinyin 
1. Download the deb file from Sogou and then run
```bash
sudo dpkg -i sogoupinyin_<VERSION>_amd64.deb
```

1. In `Setting/Region and language/Manage or Remove install languages`, change the input source from `ibus` to `fcitx4`.
1. **Important**: download dependencies by 
```bash
sudo apt install libqt5qml5 libqt5quick5 libqt5quickwidgets5 qml-module-qtquick2 && sudo apt install libgsettings-qt1
```

May need to reboot to make an effect.

### flameshot
This software has bugs when your screen resolution is not FHD. But overall, it is good. Add a custom shortcut in the keyboard setting using the command `flameshot gui` to enable the screenshot shortcut.

### Libreoffice
The menu font might be extremely small after a fresh installation. Run
```bash
sudo apt install libreoffice-gtk3
sudo apt purge libreoffice-gtk2 libreoffice-gtk
```
to fix it.

### gcc
If you run `sudo apt-get install gcc`, you might suffer from the following error:
```text
Err:1 http://security.ubuntu.com/ubuntu jammy-updates/main amd64 linux-libc-dev amd64 5.15.0-75.82
  404  Not Found [IP: 91.189.91.38 80]
E: Failed to fetch http://security.ubuntu.com/ubuntu/pool/main/l/linux/linux-libc-dev_5.15.0-75.82_amd64.deb  404  Not Found [IP: 91.189.91.38 80]
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
```

This can be solved by adding a DNS server from Alibaba. Open your DNS setting by
```bash
sudo vi /etc/resolv.conf
```

Then add Ali server inside:
```text
nameserver 223.5.5.5  
nameserver 223.6.6.6
```

Refresh:
```bash
sudo apt-get update
```
Then try `sudo apt-get install gcc` again.

### Wechat
1. https://blog.csdn.net/a772304419/article/details/128084376
1. To make the font bigger, run 
```bash
WINEPREFIX=~/.deepinwine/Deepin-WeChat deepin-wine6-stable winecfg
```
and adjust the screen resolution under the "Graphics" section.

### Easyconnect
1. Download the latest Easyconnect deb file from the official website. Try to install. If there is an error such as "the file is not supported", try the following steps.
1. Download the folder at https://github.com/unw9527/devel-notes/tree/main/easyconnect.
1. Put your Easyconnect deb file into the folder you just download.
1. Execute `install.sh`.

## Mount Google Drive
https://blog.csdn.net/weixin_44543418/article/details/115469309

## Toggle dark mode (22.04 LTS only)
1. Add [this file](https://github.com/unw9527/devel-notes/blob/main/change-theme.sh) into `~/.gsettings` (create one if it does not exist). 
1. Edit the file to add the name of your GTK3 theme. Give execution permission to this script.
1. Add your Gnome shortcut, have the command be `/home/change-theme.sh`.

## Misc
- If Evince fails to open links in PDF, try this:
```text
sudo ln -s /etc/apparmor.d/usr.bin.evince /etc/apparmor.d/disable/ 
sudo apparmor_parser -R /etc/apparmor.d/disable/usr.bin.evince
```