## Running SVO on our System

### Install usb_cam

SVO looks for the video feed on a ROS topic. You can use your favorite video publisher for this. For us `usb_cam` works well. Install it with:

`sudo apt-get install ros-indigo-usb-cam`

We recommend deactivating the preview node launched by `usb_cam` using the `image_view` package. To do this, delete the `image_view` node tag in the launch file `usb_cam-test.launch` lacated in:

`roscd usb_cam/launch/`

You can omit this step if you use the launch file in our [repository](https://github.com/Adu143/SVO) in the `script-config-launch` folder. Just copy and overwrite the launch file shown in the last step.

### Using our Launch and Configuration files

Please copy or clone all the `.yaml` files from the `script-config-launch` folder in our [repository](https://github.com/Adu143/SVO) to the directory found by:

`roscd svo_ros/param'

Do the same with the `.launch` files, except the one for usb_cam, to the directory in:

`roscd svo_ros/param`

### Run using our Scripts

We have written scripts for the different situations in which SVO could be used in our setup. Copy or clone all the `.bash` files to the home directory. To navigate there:

`cd ~`



