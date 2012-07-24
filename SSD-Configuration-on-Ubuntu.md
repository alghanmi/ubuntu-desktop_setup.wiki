Solid State Drives (SSDs) are becoming more affordable and are now a standard part of most desktop computers of worth. In order to better maintain your SSD and get the best performance out of it, more configuration needs to be done.

Please refer to the references section for a more detailed explanation of why such tweaking is needed and how it effects your system and SSD.

For the article, we will assume your SSD device is `$SSD_DRIVE`. If you with to copy and paste the code, just write the following line in your terminal:
```
export SSD_DRIVE=/dev/sdc1
```
where /dec/sdc1 is your SSD partition. You can of course repeat this for all the SSDs in your system.

### Step 0: SSD File System & Format
The ext4 file system takes complete advantage of SSDs, just make sure you turn off journaling. If you use recent versions of a disk utility such as _GParted_, you don't need to worry about sector alignment (first partition starts at sector 2048 and all partitions starts are divisible by 8). You also want to make sure that you down have a swap partition on your SSD.

### Step 1: Disable Journaling on ext4
```
sudo tune2fs -O ^has\_journal $SSD_DRIVE
sudo tune2fs -o discard $SSD_DRIVE
```

### Step 2: Enable TRIM and Disable Excessive File Metadata
Before editing your [fstab](http://www.howtogeek.com/howto/38125/htg-explains-what-is-the-linux-fstab-and-how-does-it-work/) file, you need to know the UUID of your SSD. Also, we would want to backup the fstab file just in case.
```
sudo cp /etc/fstab /etc/fstab.default
sudo blkid $SSD_DRIVE
```

To enable TRIM, we need to edit the fstab to include the `discard` option and disable access time tracking by using the `noatime` option (which implies in itself `nodiratime`). Your SSD fstab configuration should look like:
```
UUID=a6ed37e6-ee89-4621-bd35-a5e9466275ac /               ext4    noatime,discard,errors=remount-ro 0       1
```

### Step 3: The Temp Directory and Logs
TBD

### Resources
+ [Ubuntu Forums -  [xubuntu] got new ssd, what do I need to set](http://ubuntuforums.org/showpost.php?p=12054487&postcount=2)
+ [How-To Geek - How to Tweak Your SSD in Ubuntu for Better Performance](http://www.howtogeek.com/62761/how-to-tweak-your-ssd-in-ubuntu-for-better-performance/)
+ [APC - How to maximise SSD performance with Linux](http://apcmag.com/how-to-maximise-ssd-performance-with-linux.htm)