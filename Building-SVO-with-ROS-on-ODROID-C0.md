## Getting Packages and Dependencies 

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

## Building the `catkin_workspace`

For this build to work on our system, we need to take the following four aspects into account:

1. Make sure the `swap` is on. 

2. The ODROID's processor is ARM® Cortex®-A5, so type:

`export ARM_ARCHITECTURE=1`

3. It works best when it is build on only one thread using flag `-j1`.

4. `cmake` has to be forced to run again after changes are made to it. The final line to build would be:

`catkin_make -j1 --force-cmake`

NOTE: The processor and RAM chips will get hot. It is recommended to compile using a stable power source as opposed to a battery and if possible use a fan to cool the system down.

![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)