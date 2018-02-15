## Pipeline and Interfaces

Our sub-systems communicate in the following way:

![Interfaces](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27971848_10156280727980625_7212159281106830286_n.jpg?oh=1382e025961aa02008011e9a0bef00d9&oe=5B0A8AC2)

Our ROS core and packages run on the ODROID. The `usb_cam` package publishes the image from the camera so it can be accessed by the `svo`. The visualization packages `rqt` and `rviz` will run on the ground station `nest1` by exporting the ROS core to the ODROID. The interface from the ground station is `ssh` through WiFi. The position ROS topic will be sent via UART to the Paparazzi UAV flight controller.

## Important ROS Topics

The SVO algorithm publishes the following topics. The one which matters the most for us is `/svo/pose`. It consists of three float64 numbers representing x, y, and z position relative to the origin set when the first second-frame was found (localization start).

![topics](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27751958_10156280688890625_826502602384934275_n.jpg?oh=c7a14f344f03baff76d4bbc95a0bba2a&oe=5B0C46DC)
