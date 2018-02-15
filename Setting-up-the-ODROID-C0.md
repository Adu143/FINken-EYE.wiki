# Booting the ODROID C0

REMARK: The best way to boot and run the algorithm on the ODROID the way we have done it would be to clone our prototype MicroSD card. We have tried several times cloning it using the `dd` tool, but there has always been some type of corruption. If you find a way to successfully clone the prototype card and it boots successfully, then just skip to the [Run using our Scripts](https://github.com/Adu143/SVO/wiki/Running#run-using-our-scripts) section of the [[Running]] page.

To run SVO, we use ROS Indigo on Ubuntu 14.04. For building, a swap file or partition of at least 100 MB is essential. Following are detailed steps to set this up. If you have this setup already, you can skip to the [[Building SVO with ROS on ODROID C0]] page after reading the following remark.

IMPORTANT: The ODROID for now is running with no RTC battery, which means the current date and time will not be up-to-date after disconnecting the system from the power source. This could cause some issues especially when connecting to the internet and local network. To fix this, update the current time after boot with:

```
sudo date NNDDHHMMYYYY
# Where (N) is Month, (D)ay, (H)our, (M)inute and (Y)ear.
```

* A time update from a server is possible with packages such as 'rdate' and 'ntp'. A time server from our lab will be soon available. Refer to this [link](https://unix.stackexchange.com/questions/79112/how-do-i-set-time-and-date-from-the-internet) for various methods to do this if desired. We tried using the NTPS2-1.uni-magdeburg.de server but the implementation was not stable enough. We think that installing an RTC battery would be best for keeping the system time in sync with the hardware time. For now, updating at boot works fine.

## Run the Ubuntu OS on the Odroid.

1. Choose an OS image: The Odroid C0 works best with the Ubuntu image recommended by the manufacturer for ODROID C1. From http://de.eu.odroid.in/ubuntu_14.04lts/ download the image "ubuntu-14.04.3lts-lubuntu-odroid-c1-20151020.img.xz"

2.  You can check the integrity of the file by generating a md5sum value with md5sum command in Linux. Compare this value with the content in the file with extension .md5sum available on the image download link.

3. Uncompress the .xz file: For Linux, **unxz** is recommended since other tools could damage the binary data.

4. Choose the storage media: The Odroid can use eMMC or MicroSD. We use a MicroSD. A complete compatibility list is still not available, but we have successfully tried Kingston(tm) Class 10 UHS-1, and Samsung (tm) EVO UHS-1 cards. Also, Sandisk(tm) is recommended by the manufacturer. 

   * UHS-1 SD models can be used, which are about 2 times faster than a normal class 10 cards. Check if your card has the UHS-1 logo and refer to step 7 after flashing.

5. Flash the image to the card: First, unmount the empty SD card. You can find its name by using the first of the following lines: 

```
sudo fdisk -l
sudo umount /dev/mmcblk0
```

  * Use the `dd` tool in Ubuntu. The 'if' (input file) in this case will be the image and 'of' the SD card. A block size (bs) of 4M seems to work fine for us.

`sudo dd if=~/ubuntu-14.04.3lts-lubuntu-odroid-c1-20151020.img of=/dev/mmcblk0 bs=4M`

  * Even if the console is not giving updates on the process, the process is running. It could take up to 15 minutes.

6. Insert the SD card on the ODROID and turn on.

7. If the ODROID does not boot, Check the `boot.ini` file in the SD card for the following. Uncommenting/commenting the line will help: 

```
# UHS Card Configuration
# Uncomment the line below to __DISABLE__ UHS-1 MicroSD support
# This might break boot for some brand models of cards.
# setenv disableuhs "disableuhs"
```

8. It is recommended to set up the network connection after the first boot so you are able to ssh to the board wirelessly for further setup. You could achieve this by connecting the WiFi module to one of the USBs and either by using an HDMI display and populating the other USB port to use a mouse and keyboard with a USB 2.0 or lower hub or by soldering pins to the UART and connecting using one of the USB to UART probes available at our lab. Afterwards, access the board with:
```
ssh odroid@odroid
#password: odroid
```
## Installing ROS Indigo

1. To safely install ROS, the Ubuntu repositories have to be configured to allow "restricted," "universe," and "multiverse." Also, your system locale, sources.list and keys should be set up. For this, follow the instructions here: http://wiki.ros.org/indigo/Installation/UbuntuARM

2. After the set-up is done, the base installation should suffice since the GUI tools `rqt` and `rviz` would only be used on the monitoring system to visualize results. 
  * NOTE: rqt could be used for visualization locally as it is not recommended to run rviz on most ARM-based CPUs. In the case of our ODROID it does not work well.

```
sudo apt-get update
sudo apt-get install ros-indigo-ros-base
```

3. After ROS is installed, you need to initialize `rosdep` and setup the environment. Follow the instructions also provided in this links http://wiki.ros.org/indigo/Installation/UbuntuARM and refer to the tutorials provided there for further help with ROS. 

## Creating a Swap FIle:

The RAM memory available on the ODROID is not enough to compile the packages necessary to run SVO. For us, the building would always stop at 98%, which was the time of compiling `Vikit` (Vision-Kit), a necessary dependency. Fixing this is as easy as creating a Swap file with at least 100 MB, as follows:
```
sudo dd if=/dev/zero of=~/swap bs=1024 count=100000
sudo mkswap ~/swap

#A UUID will be displayed. Copy and paste it on a new line on the 'fstab' accessed later
#in this format: UUID=824bfe4f-72f4-4a77-80c5-0f365b1913b1 none            swap    sw              0       0
#replacing with your UUID.
#This helps for a more robust way to name devices which will persist after shutdown.

sudo vim /etc/fstab
sudo swapon ~/swap
```

You can check if it is activated by using `htop`. The swap can be turned off after building using `sudo swapoff ~/swap`. Running SVO does not make much use of it.

![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)