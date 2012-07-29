[Hulu](http://www.hulu.com/) had the common sense to create a Linux desktop client for their service. [Hulu Desktop for Linux)[http://www.hulu.com/labs/hulu-desktop-linux] is available as a deb package on the Hulu website.

We start by downloading the Ubuntu deb package:
+ 64-bit Systems
```bash
wget http://download.hulu.com/huludesktop_amd64.deb
```
+ 32-bit Systems
```bash
wget http://download.hulu.com/huludesktop_i386.deb
```

Now, we install the deb package:
```bash
sudo dpkg -i huludesktop_*.deb
```