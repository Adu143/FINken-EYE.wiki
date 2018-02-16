# Running SVO on our System

If you have successfully cloned the prototype card, skip to run instructions in the [last section](https://github.com/Adu143/FINken-EYE/wiki/Running#to-run-svo-on-a-dataset).

## Install usb_cam

SVO looks for the video feed on a ROS topic. You can use your favorite video publisher for this. For us `usb_cam` works well. Install it with:

`sudo apt-get install ros-indigo-usb-cam`

We recommend deactivating the preview node launched by `usb_cam` using the `image_view` package. To do this, delete the `image_view` node tag in the launch file `usb_cam-test.launch` lacated in:

`roscd usb_cam/launch/`

You can omit this step if you use the launch file in the [script-config-launch](https://github.com/Adu143/SVO/tree/master/script-config-launch) of our repository. Just copy or clone and overwrite the launch file shown in the last step.

## Setting Parameters for SVO:

There are two types of files which can be changed to modify SVO's high-level behaviour:

### Configuration files

The configuration `.yaml` files are located in `svo_ros/param`. There are two types:

* `vo_fast` and `vo_accurate` give detection parameters to SVO which define two modes with these names.

* `camera_atan` and `camera_pinhole` are parameters for the video input of SVO. We use the pinhole model and obtained configuration parameters for our camera with this packet: http://wiki.ros.org/camera_calibration. For information about the models supported by SVO, go here: https://github.com/uzh-rpg/rpg_svo/wiki/Camera-Calibration.

To use our configuration files: Please copy or clone all the `.yaml` files from the [script-config-launch](https://github.com/Adu143/SVO/tree/master/script-config-launch) folder from our repository to:

`roscd svo_ros/param`

### Launch Files

These files let the user set some more parameters and tell SVO which configuration files to use.

Copy or clone all the `.launch` files, except the ones for usb_cam, from [script-config-launch](https://github.com/Adu143/SVO/tree/master/script-config-launch) to:

`roscd svo_ros/launch`

## Run using our Scripts

We have written scripts for the different situations in which SVO could be used in our setup for both the ODROID and the ground station. Their function is to export and start the ROS core and to run the different packages and nodes needed. Look into them to better understand what needs to run for SVO to work.

On the ODROID, Copy or clone all the `SvoLiveSvo.sh`, `SvoSet.sh` and `SvoDatasetRun.sh` in [script-config-launch](https://github.com/Adu143/SVO/tree/master/script-config-launch) to the home directory. To navigate there:

`cd ~`

On the ground station copy or clone the Scripts starting with 'SvoSetupClient.sh'. Copy `working-svo.rviz` the rviz config file.

### To run SVO on a dataset:

Make sure to set the proper IPs or hostnames in the scripts. Refer comments inside the scripts

1. Download this example dataset: rpg.ifi.uzh.ch/datasets/airground_rig_s3_2013-03-18_21-38-48.bag

2. On the ODROID: Run this script `./SvoDatasetRun.sh`

3. On the `nest1`: Run `./SvoSetupClient.sh` to visualize the results in `RViz`. Run `rqt` to open `rqt` (not needed usually)

### To run SVO on live camera:

1. On the ODROID: Run this script `./SvoLiveSvo.sh`

2. On the `nest1`: Run `./SvoSetupClient.sh` visualize the results in `rviz`. 

### Remarks at Runtime

We use the hostnames in our scripts to refer to each of the systems. If some messages about not finding the core or if there is no connection over ROS between the systems, there might be a problem with the DNS server. You can replace the hostnames in the scripts with the corresponding IP addresses if needed.

On the `nest1`:
`Rviz` shows the video with features detected together with a point cloud mapping the environment.
`rqt` has many plugins which we have used to gather data such as the Node and Package Graphs, Topic Monitor, SVO for seeing logs and controlling the runs, the Logger Level to lower the number of logs, among others.

On the ODROID: 
For live runs, sometimes when running the script usb_cam does not run properly. Just restart the script and it should run fine. To exit smoothly it is better to type 'q' instead of `control+c`. 

Some of the processes may remain live after the run. Use `ps` to see if any process stayed and to close use `kill xxxx` where xxxx is the PID.

![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)