# Setting up the Odroid for SVO

To run SVO, we use ROS Indigo on Ubuntu 14.04. For building, a swap file or partition of at least 100 MB is essential. Following are detailed steps to set this up. If you have this setup already, you can skip to the `Building SVO` section below.

IMPORTANT: The ODROID for now is running with no RTC battery, which means the current date and time will not be up-to-date after disconnecting the system from the power source. This could cause some issues especially when connecting to the internet and local network. To fix this, update the current time after boot with:

```
sudo date NNDDHHMMYYYY
# Where (N) is Month, (D)ay, (H)our, (M)inute and (Y)ear.
```

* A time update from a server is possible with packages such as 'rdate' and 'ntp'. A time server from our lab will be soon available. Refer to this link for setup instructions if this method is desired. https://unix.stackexchange.com/questions/79112/how-do-i-set-time-and-date-from-the-internet . We think that installing an RTC battery would be best for keeping the system time in sync with the hardware time. For now, updating at boot works fine.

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

#You will get a UUID number. Copy this ID and paste it on the next file
#in this format: UUID=824bfe4f-72f4-4a77-80c5-0f365b1913b1 none            swap    sw              0       0
#replacing with your UUID.
#This helps for a more robust way to name devices which will persist after shutdown.

sudo vim /etc/fstab
sudo swapon ~/swap
```

You can check if it is activated by using `htop`. The swap can be turned off after building using `swapoff`. Running SVO does not make much use of it.

## Building SVO

### Getting Packages and Dependencies

To build SVO we require two different workspaces, one for plain 'Cmake' projects `Sophus`, `Fast` and optionally `g2o` (which we do not use) and one for 'catkin_make' projects `rpg_vikit` and `rpg_svo`. Make sure to clone in the right folder. 

* For the full instructions and to read the author's papers. please refer to https://github.com/uzh-rpg/rpg_svo

#### Sophus - Lie groups

Sophus by Hauke Strasdat implements Lie groups that we need to describe rigid body transformations. Checkout in your workspace for plain CMake projects.

    cd workspace
    git clone https://github.com/strasdat/Sophus.git
    cd Sophus
    git checkout a621ff
    mkdir build
    cd build
    cmake ..
    make

You don't need to install the library since `cmake ..` writes the package location to `~/.cmake/packages/` where CMake can later find it.

#### Fast - Corner Detector

The Fast detector by Edward Rosten is used to detect corners.
To simplify installation we provide a CMake package that contains the fast detector from the libCVD library (http://www.edwardrosten.com/cvd/).

    cd workspace
    git clone https://github.com/uzh-rpg/fast.git
    cd fast
    mkdir build
    cd build
    cmake ..
    make

#### g2o - General Graph Optimization _OPTIONAL_

Only required if you want to run bundle adjustment. It is not necessary for visual odometry. In fact, we don't run it on our MAVs.
g2o requires the following system dependencies: `cmake, libeigen3-dev, libsuitesparse-dev, libqt4-dev, qt4-qmake, libqglviewer-qt4-dev`, install them with `apt-get`
    
I suggest an out-of-source build of g2o:

    cd workspace
    git clone https://github.com/RainerKuemmerle/g2o.git
    cd g2o
    mkdir build
    cd build
    cmake ..
    make
    sudo make install

If you don't want to make a system install, then you can replace the cmake command with `cmake .. -DCMAKE_INSTALL_PREFIX:PATH=$HOME/installdir` 

#### vikit - Some useful tools that we need

vikit for contains camera models, some math and interpolation functions that SVO needs.
vikit is a catkin project, therefore, download it into your catkin workspace source folder.

    cd catkin_ws/src
    git clone https://github.com/uzh-rpg/rpg_vikit.git

#### ROS dependencies

Sometimes `cmake-modules` is missing (required for including Eigen in ROS Indigo):

    sudo apt-get install ros-indigo-cmake-modules

#### SVO

Now we are ready to build SVO.
Clone it into your catkin workspace

    cd catkin_ws/src
    git clone https://github.com/uzh-rpg/rpg_svo.git

If you installed g2o then set `HAVE_G2O` in `svo/CMakeLists.txt` to TRUE.

If you installed g2o in `$HOME/installdir`, you can tell find_package by setting the environment variable `G2O_ROOT`

    export G2O_ROOT=$HOME/installdir

### Building the `catkin_workspace`

For this build to work on our system, we need to take the following four aspects into account:

1. Make sure the `swap` is on. 
2. The ODROID's processor is ARM® Cortex®-A5, so type:

`export ARM_ARCHITECTURE=1`

3. It works best when it is build on only one thread using flag `-j1`.

4. `cmake` has to be forced to run again after changes are made to it. The final line to build would be:

`catkin_make -j1 --force-cmake`

NOTE: The processor and RAM chips will get hot. It is recommended to compile using a stable power source as opposed to a battery and if possible use a fan to cool the system down.
    