# Running SVO on our System

If you have successfully cloned the prototype card, skip to the last section.

## Install usb_cam

SVO looks for the video feed on a ROS topic. You can use your favorite video publisher for this. For us `usb_cam` works well. Install it with:

`sudo apt-get install ros-indigo-usb-cam`

We recommend deactivating the preview node launched by `usb_cam` using the `image_view` package. To do this, delete the `image_view` node tag in the launch file `usb_cam-test.launch` lacated in:

`roscd usb_cam/launch/`

You can omit this step if you use the launch file in our [repository](https://github.com/Adu143/SVO) in the `script-config-launch` folder. Just copy and overwrite the launch file shown in the last step.

## Setting Parameters for SVO:

There are two types of files which can be changed to modify SVO's high-level behaviour:

### Configuration files

The configuration `.ymal` files are located in `svo_ros/param`. There are two types:

* `vo_fast` and `vo_accurate` give detection parameters to SVO which define two modes with these names.

* `camera_atan` and `camera_pinhole` are parameters for the video input of SVO. We use the pinhole model and obtained configuration parameters for our camera with this packet: http://wiki.ros.org/camera_calibration. For information about the models supported by SVO, go here: https://github.com/uzh-rpg/rpg_svo/wiki/Camera-Calibration.

To use our configuration files: Please copy or clone all the `.yaml` files from the `script-config-launch` folder in our [repository](https://github.com/Adu143/SVO) to:

`roscd svo_ros/param`

### Launch Files

These files let the user set some more parameters and tell SVO which configuration files to use.

Copy or clone all the `.launch` files, except the ones for usb_cam, from the [`script-config-launch`](https://github.com/Adu143/SVO) to:

`roscd svo_ros/launch`

## Run using our Scripts

We have written scripts for the different situations in which SVO could be used in our setup. Copy or clone all the `.bash` files starting with '' from [`script-config-launch`](https://github.com/Adu143/SVO) to the home directory. To navigate there:

`cd ~`

On the ground station copy or clone the Scripts starting with ' '.

![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)