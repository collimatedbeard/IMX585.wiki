# Getting 16-bit ClearHDR to work on IMX585

## Warning: Work in progress!

This is companion guide to the video [YT link](https://www.youtube.com/@collimatedbeard). 

This guide should be kept up to date since videos on YouTube can't be easily maintained. However, feel free to refer to video since some things are much easier to understand that way.

### SD Card install

First, get latest Raspbian image and write it to SD card using tool of your choice. In the video, I used [Raspberry Pi Imager](https://www.raspberrypi.com/software/), but you are free to use whatever you prefer.
At this point, I usually set hostname, user, pass and network parameters.

Check if the system is booting properly. Update everything on your install and install some additional software if you prefer. I like to add ```sudo apt install mc screen zsh```. Midnight Commander is a file manager, I find it a lot easier as all-in-one solution for manipulating files. Screen is useful if you want to start some long process over SSH and then let it continue even when you disconnect.

### SSD
Next up is formatting and mounting SSD.
- Run ```sudo fdisk -l``` to check is system found your drive (it will usually be /dev/nvme0n1, you can check by looking at "Disk Model:" label in fdisk output). Once you know where is your drive we can run ```sudo fdisk /dev/nvme0n1``` to partition the drive. This is fairly simple since we need only one disk covering entire drive. Hit __n__ for new, then __p__ for primary partition, everything else should be fine as default (__1__ for partition number, first and last sector). Hit __w__ to exit out, writing the partition table to disk. 
- We can format the drive as EXT4: ```sudo mke2fs -t ext4 -O ^has_journal /dev/nvme0n1p1```. This will not use journaling support of EXT4 since it is not needed and it might slow down the writes on already slow Pi5.
- Now we want to add a line to ```/etc/fstab``` file so drive will automount every time Pi starts. You can run ```sudo blkid``` to get PARTUUID string that we will use to identify the partition. Your entry to fstab should look like  
```PARTUUID="XXXXXXXXX" /mnt    ext4    user,nofail,exec,noatime    0   0```  
Where __XXXXXXXXX__ is the string from blkid command.

I usually clone and compile Linux kernel on SSD in hopes that it will be slightly faster, that is the reason for exec parameter in fstab.

You can reboot now to test if automounting works properly.

### 585 Drivers

Let's set up the camera by following a guide on [StarlightEye quickstart guide](https://github.com/will127534/StarlightEye/wiki/StarlightEye-Quick-Start-Guide). Reboot, set ```config.txt``` and that should leave you with a working camera.

### Patching for 16-bit support

To get proper a 16-bit support, we need to patch few things.
 - Comment out RPi Linux kernel patch [98b1f0d](https://github.com/raspberrypi/linux/commit/98b1f0dbb23faf3e96005a25f6acb95b64afce43). I simply commented out ```.csi_dt = MIPI_CSI2_DT_RAW16,``` in all five instances.
 - Add support for 16-bit into rpicam-apps. Version from Will Whangs repository does not have line ```{ Mode(0, 0, 16, false), libcamera::formats::SBGGR16 },``` so we need to add it.
 - Recompile kernel using instructions from [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/computers/linux_kernel.html)
 - Reboot to check if everything is working
 - You need to compile kernel module once again for new kernel and you should be able to see output from your camera.

 As explained in the video, preview will not work correctly, no matter what. However, your raw files should be recorded correctly now.

 You can clone 585Multitool.py as explained in the readme of this project and test it out.