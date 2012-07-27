The eclipse available in the standard [Ubuntu repository](http://packages.ubuntu.com/eclipse) is usually one or two versions behind the [latest eclipse release](http://www.eclipse.org/downloads/). This wiki page will help you install the latest stable release and setup eclipse properly on your desktop.

## Install Eclipse
### Step 0: Download
Head to the official [eclipse download page](http://eclipse.org/downloads/) or run the following command on the terminal:
```bash
xdg-open http://eclipse.org/downloads/
```
Now, download your desired version of eclipse to your `Downloads` directory. Personally, I prefer the _Eclipse IDE for Java EE Developers_ package.

### Step 1: Setup
The following shell script will unpack and install eclipse for you:
```bash
sudo tar zxvf ~/Downloads/eclipse-*.tar.gz -C /opt/
sudo chown -R root:root /opt/eclipse/
sudo ln -s /opt/eclipse/eclipse /usr/bin/
echo "[Desktop Entry]" | sudo tee /usr/share/applications/eclipse.desktop
echo "Name=Eclipse IDE" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Comment=Integrated Development Environment" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "TryExec=/opt/eclipse/eclipse" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Exec=/opt/eclipse/eclipse" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Icon=/opt/eclipse/icon.xpm" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Categories=Development;IDE;Java;" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Terminal=false" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Type=Application" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "StartupNotify=true" | sudo tee -a /usr/share/applications/eclipse.desktop
rm ~/Downloads/eclipse-*.tar.gz
```
Now, you have eclipse installed along with an application launcher icon.

## Configure Eclipse
### Adding Software Sites
Configure the URLs eclipse uses to look for updates:

1. Window -> Preference
1. Install/Update -> Available Software Sites
1. Add
    + Name: Eclipse Project Update
    + Location: http://download.eclipse.org/eclipse/updates/4.2
