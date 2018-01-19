SVO
===

Presentation [[Presentation]]

This code implements a semi-direct monocular visual odometry pipeline.

Video: http://youtu.be/2YnIMfw6bJY

Paper: http://rpg.ifi.uzh.ch/docs/ICRA14_Forster.pdf

The different vSLAM techniques and their comparison overview can be viewed in [[Background Work]]

### Build Procedure

Hardware description and interfaces with FINken [[Hardware]]

How to build on ODROID C0 [[SVO in Odroid C0]]

#### Dependencies
SVO can be used conveniently with ROS (www.ros.org).
We use two workspaces, one for the plain CMake projects `Sophus`, `Fast` and optionally `g2o` and another workspace for the ROS-Catkin projects `rpg_vikit` and `rpg_svo`. Make sure to clone in the right folder.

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

    sudo apt-get install ros-hydro-cmake-modules

(replace `hydro` with your distribution).

#### SVO

Now we are ready to build SVO.
Clone it into your catkin workspace

    cd catkin_ws/src
    git clone https://github.com/uzh-rpg/rpg_svo.git

If you installed g2o then set `HAVE_G2O` in `svo/CMakeLists.txt` to TRUE.

If you installed g2o in `$HOME/installdir`, you can tell find_package by setting the environment variable `G2O_ROOT`

    export G2O_ROOT=$HOME/installdir

Finally, build:

    catkin_make
    


#### Disclaimer

This version of SVO has been tested under ROS Indigo with Ubuntu 14.04 LTS on Odroid C0 embedded board. This is research code, any fitness for a particular purpose is disclaimed.

#### Citations

This project is based on the rpg_svo developed by Forster et. al and we are using it purely for academic purposes. For the latest updates and code please refer to https://github.com/uzh-rpg/rpg_svo:

    @inproceedings{Forster2014ICRA,
      author = {Forster, Christian and Pizzoli, Matia and Scaramuzza, Davide},
      title = {{SVO}: Fast Semi-Direct Monocular Visual Odometry},
      booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
      year = {2014}
    }


The source code used is released under a GPLv3 licence. 
    
#### Code Documentation

The API is documented here: http://uzh-rpg.github.io/rpg_svo/doc/

#### Instructions

See the Wiki for more instructions. https://github.com/uzh-rpg/rpg_svo/wiki

#### Contributing

You are very welcome to contribute to SVO by opening a pull request via Github.
I try to follow the ROS C++ style guide http://wiki.ros.org/CppStyleGuide