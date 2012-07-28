Canonical provides a version of Skype in its [partner repository](https://help.ubuntu.com/community/Skype), however, it is a very outdated version. Hence, we will get the latest version from the Skype website.

First, head to the Linux download page on the Skype website and download the Ubuntu package. Make sure to pic the appropriate architecture (x
```bash
xdg-open http://www.skype.com/intl/en-us/get-skype/on-your-computer/linux/
```

```bash
#Install deb package
sudo dpkg -i ~/Downloads/skype-ubuntu_*.deb

#Delete package
rm ~/Downloads/skype-ubuntu_*.deb
```