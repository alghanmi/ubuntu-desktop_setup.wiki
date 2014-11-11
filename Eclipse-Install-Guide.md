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
#Extract files
sudo tar zxvf ~/Downloads/eclipse-*.tar.gz -C /opt/
#Change ownership to root
sudo chown -R root:root /opt/eclipse/

#Create launch script in /usr/bin
echo '#!/bin/sh' | sudo tee /usr/bin/eclipse
echo 'export ECLIPSE_HOME="/opt/eclipse"' | sudo tee -a /usr/bin/eclipse
echo '$ECLIPSE_HOME/eclipse $*' | sudo tee -a /usr/bin/eclipse
sudo chmod 755 /usr/bin/eclipse

#Create menu entry
echo "[Desktop Entry]" | sudo tee /usr/share/applications/eclipse.desktop
echo "Name=Eclipse IDE" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Comment=Integrated Development Environment" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "TryExec=/usr/bin/eclipse" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Exec=/usr/bin/eclipse" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Icon=/opt/eclipse/icon.xpm" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Categories=Development;IDE;Java;" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Terminal=false" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "Type=Application" | sudo tee -a /usr/share/applications/eclipse.desktop
echo "StartupNotify=true" | sudo tee -a /usr/share/applications/eclipse.desktop

#Delete the eclipse tarball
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
1. Add
    + Name: Eclipse Juno Builds
    + Location: http://download.eclipse.org/releases/juno/

### Install Development Packages 
Here is a list of eclipse projects that are needed to make eclipse a complete solution for all your programming needs. You can install them through:

1. Help -> Install New Software
1. Work with -> All Available Sites

+ Collaboration
    - Dynamic Lagnuages Toolkit
    - Eclipse EGit
    - Eclipse EGit Mylyn GitHub Feature
    - EGit Import Support
    - EGit Mylyn
    - m2e - Maven Integration for Eclipse
    - Mylyn Context Connector: C/C++ Development
    - Mylyn Context Connector: Eclipse IDE Development
    - Mylyn Context Connector: Java Development
    - Mylyn Versions Connector: Git
    - Mylyn WikiText
+ General Purpose Tools
    - Dynamic Languages Toolkit - Core Frameworks
    - Dynamic Languages Toolkit - Remote Development Support
    - m2e Maven Integration for Eclipse
+ Programming Languages
    - C/C++ Call Graph Visualization
    - C/C++ Development Tools
    - C/C++ Library API Documentation Hover Help
    - Eclipse Java Development Tools
    - JavaScript Development Tools
    - PHP Developement Tools (PDT) SDK Feature
+ Web, XML, Java EE and OSGi Enterprise Development
    - Eclipse Java EE Developer Tools
    - Eclipse Java Web Developer Tools
    - Eclipse XML Editors and Tools
    - Eclipse XSL Developer Tools
    - JavaScript Development Tools
    - JavaServer Faces Tools (JSF) Project
    - JAX-WS DOM Tools
    - JAX-WS Tools
    - Rich Ajax Platform (RAP) Tools
    - Web Page Editor
    - WST Server Adapters

## Unity Tweaks
Eclipse is black listed in [Unity's App Menu](http://www.excession.org.uk/blog/eclipse-and-ubuntu-unity.html). Therefore, you will notice that is does not use the global menu. You can de-list Eclipse from the black list by simply renaming Eclipse to Zclipse:
```bash
#Backup library
sudo cp /usr/lib/gtk-2.0/2.10.0/menuproxies/libappmenu.so /usr/lib/gtk-2.0/2.10.0/menuproxies/libappmenu.so.$(date +%Y-%m-%d)
#Rename Eclipse
sudo sed -i 's/Eclipse/Zclipse/g' /usr/lib/gtk-2.0/2.10.0/menuproxies/libappmenu.so
#Reload
sudo ldconfig
```