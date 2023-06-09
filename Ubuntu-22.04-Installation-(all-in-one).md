* Rufus: Large FAT32, 32kB (should be the default value)
* Set up disk partition **before** entering USB boot
* Sogou Pinyin installation
    1. Download the deb file from Sogou and then `sudo dpkg -i sogoupinyin_<VERSION>_amd64.deb`
    2. In `Setting/Region and language/Manage or Remove install languages`, change input source from `ibus` to `fcitx4`
    3. **Important**: download dependencies by `sudo apt install libqt5qml5 libqt5quick5 libqt5quickwidgets5 qml-module-qtquick2 && apt install libgsettings-qt1`. May need to reboot to make it work
* Clash