As an [Android](http://www.android.com/) fan and an owner of multiple Android devices, having the SDK installed comes in handy.

### Step 0: Download
Head to the official [Android SDK](http://developer.android.com/sdk/) page or execute the following command:
```bash
xdg-open http://developer.android.com/sdk/
```
and download the latest version of the SDK.

### Step 1: Setup
The following shell script will unpack and install the Android SDK for you. You will notice that after the unpacking, we are requesting an update of the SDK. That is because the downloaded file only contains basic SDK tools without any platform files or libraries. Here is a quote from the SDK read me file:
> The Android SDK archive initially contains only the basic SDK tools. It does not contain an Android platform or any third-party libraries. In fact, it doesn't even have all the tools you need to develop an application.

```bash
#Extract files
sudo tar zxvf ~/Downloads/android-sdk_*.tgz -C /opt/
#Change ownership to root & fix permissions
sudo chown -R root:root /opt/android-sdk-linux*/
sudo find /opt/android-sdk-linux/ -maxdepth 1 -type d -exec chmod 755 {} \;

#Download the development libraries and platform tools
sudo /opt/android-sdk-linux/tools/android update sdk --no-ui

#Delete the sdk tarball
rm ~/Downloads/android-sdk_*.tgz
```