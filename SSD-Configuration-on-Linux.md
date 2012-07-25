Solid State Drives (SSDs) are becoming more affordable and are now a standard part of most desktop computers of worth. In order to better maintain your SSD and get the best performance out of it, more configuration needs to be done.

Please refer to the references section for a more detailed explanation of why such tweaking is needed and how it effects your system and SSD.

For the article, we will assume your SSD partition is `$SSD_DRIVE`. If you with to copy and paste the code, just write the following line in your terminal:
```bash
export SSD_DRIVE=/dev/sda1
```
where `/dec/sda1` is your SSD partition.

### Step 0: SSD File System & Format
The ext4 file system takes complete advantage of SSDs, just make sure you turn off journaling. If you use a recent version of a disk utility such as _GParted_ or a LiveCD from a newly release distro, you don't need to worry about sector alignment (first partition starts at sector 2048 and all partitions starts are divisible by 8).

Also, you may want to have your swap partition on a regular spinning disk not your SSD.

### Step 1: Disable Journaling on ext4
```bash
sudo tune2fs -O ^has_journal $SSD_DRIVE
sudo tune2fs -o discard $SSD_DRIVE
```

### Step 2: Enable TRIM and Disable Excessive File Metadata
Before editing your [`/etc/fstab`](http://www.howtogeek.com/howto/38125/htg-explains-what-is-the-linux-fstab-and-how-does-it-work/) file, you need to know the UUID of your `$SSD_DRIVE`. Also, we would want to backup the fstab file just in case.
```bash
sudo cp /etc/fstab /etc/fstab.$(date +%Y-%m-%d)   #Backup fstab
sudo blkid $SSD_DRIVE                             #Find UUID
```

To enable TRIM, we need to edit the fstab to include the `discard` option and disable access time tracking by using the `noatime` option (which also implies `nodiratime`). Your SSD fstab configuration should look like the following line, but with a different UUID:
```bash
UUID=a6ed37e6-ee89-4621-bd35-a5e9466275ac  /     ext4    noatime,discard,errors=remount-ro 0       1
```

### Step 3: The Temp Directory and Logs
To reduce writing to the SSD, we will be using `tmpfs` (i.e. RAM-disk) to store the system cache and temp directory. You can use the same for logs `/var/log`, however, I like to keep my logs between reboots so I will use the regular disk for that. Add the following lines to the `/etc/fstab`.
```bash
tmpfs   /tmp       tmpfs   defaults,noatime,mode=1777   0  0
tmpfs   /var/spool tmpfs   defaults,noatime,mode=1777   0  0
tmpfs   /var/tmp   tmpfs   defaults,noatime,mode=1777   0  0
```

### Step 4: Scheduler
To maximize performance, you should change the I/O queue scheduler from the kernel's CFQ (Completely Fair Queuing) to deadline _(preferred)_ or NOOP. Lets say your `$SSD_DRIVE` is /dev/sd**X**1/ (where _X_ is the letter of your device). To update the scheduler, you should add the following line to `/etc/rc.local` above the `exit 0` line (after replacing _X_ with your device letter):
```bash
echo deadline > /sys/block/sdX/queue/scheduler
```

### Resources
+ [Ubuntu Forums -  [xubuntu] got new ssd, what do I need to set](http://ubuntuforums.org/showpost.php?p=12054487&postcount=2)
+ [How-To Geek - How to Tweak Your SSD in Ubuntu for Better Performance](http://www.howtogeek.com/62761/how-to-tweak-your-ssd-in-ubuntu-for-better-performance/) 
+ [APC - How to maximise SSD performance with Linux](http://apcmag.com/how-to-maximise-ssd-performance-with-linux.htm)