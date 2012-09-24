1. Gedit
	- Edit -> Preferences -> View
		+ &#x2713; Display line numbers
		+ &#x2717; Enable text wrapping
		+ &#x2713; Highlight current line
		+ &#x2713; Highlight Matching brackets
	- Edit -> Preferences -> Editor
		+ &#x2713; Enable automatic indentation
		+ &#x2717; Create a backup copy of files before saving
	- Edit -> Preferences -> Font & Colors -> Color Scheme
		+ Press &#43;

1. Mouse & Touchpad
	- Touchpad -> Enable Two Fingure Scrolling

1. Appearance
	- Autohide the Launcher -> ON

1. Time & Date -> Clock
	- In the clock, show:
		- Weekday
		- Date & Month
	- In the clock's menu, show
		- Time in other locations
		- Choose Locations
1. Privacy -> Files
	- Don't record activity for following type of files:
		- Instant Messaging
		- Audio
		- Website
		- Video
		- E-Mail
		- Image

1. XChat
	- Edit User Information
	- Networks -> FreeNode -> Edit
		* Servers for FreeNode: `irc.freenode.net/7000`
		* Auto connect to this network at Startup
		* Use SSL for all the servers on this network
		* Nickserv password

1. Disable Suspend, Sleep & Hibernate keyboard buttons (the functionality exists, keyobard buttons are disabled)
```bash
	gsettings set org.gnome.settings-daemon.plugins.power button-suspend "nothing"
	#gsettings set org.gnome.settings-daemon.plugins.power button-suspend "suspend"
	gsettings set org.gnome.settings-daemon.plugins.power button-sleep "nothing"
	#gsettings set org.gnome.settings-daemon.plugins.power button-sleep "hibernate"
	gsettings set org.gnome.settings-daemon.plugins.power button-hibernate "nothing"
	#gsettings set org.gnome.settings-daemon.plugins.power button-hibernate "hibernate"
```		

1. dot files configurations