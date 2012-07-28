Canonical provides a version of Skype in its [partner repository](https://help.ubuntu.com/community/Skype), however, it is an outdated version. Hence, we will get the latest version from the [Skype](http://www.skype.com/) website.

### Installation
First, head to [Skype's Linux download page](http://www.skype.com/intl/en-us/get-skype/on-your-computer/linux/) and download the Ubuntu package. Make sure to pick the appropriate architecture (32-bit or 64-bit) for your machine.
```bash
xdg-open http://www.skype.com/intl/en-us/get-skype/on-your-computer/linux/
```

Installing Skype, now, is as easy as:
```bash
#Install deb package
sudo dpkg -i ~/Downloads/skype-ubuntu_*.deb

#Delete package
rm ~/Downloads/skype-ubuntu_*.deb
```

### System Notifications
As of the time of writing this document, Skype is designed to use the GNOME notification system witch does not work out of the box with Unity. The most obvious solution is to [add Skype to the system tray white list](https://gist.github.com/3192398), however, I found [Skype Wrapper](http://www.omgubuntu.co.uk/2011/11/skype-wrapper-0-4-adds-unity-features-menu-avatars-and-extra-settings/) following to be a much more elegant and nice approach. Here is how to set it up:
```bash
sudo add-apt-repository ppa:skype-wrapper/ppa
sudo apt-get update
sudo apt-get install skype-wrapper
```