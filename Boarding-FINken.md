### IMPORTANT: 

* There are only two USB ports on the board, so it is difficult to have all the necessary peripherals connected together with a mouse and keyboard. We have tried using hubs but the camera does not send clean image when connected to the hub together with some other peripheral. 
* The best way to build a fully working prototype is to first have a MicroSD card which boots on the system before doing any permanent connections. The network connection should be set up after the first boot so you are able to ssh to the board wirelessly for further setup. You could set this up by connecting the WiFi module to one of the USBs and either by using an HDMI display and populating the other USB port to use a mouse and keyboard with a USB 2.0 or lower hub or by soldering pins to the UART and connecting using one of the USB to UART probes available at our lab. 
* After the WiFi module is set, access the board with:
```
ssh odroid@odroid
#password: odroid
```

## Wiring

* The 5V 2.5A regulator replaces the 5V 1A regulator on the FINKEN wired in the same way.
* ODROID
  * USB: One for the WiFi Module and the other for the camera. The board is accessed wirelessly through `ssh`.
  * UART: Some pins could be added for easy access for wired `ssh` connection.
  * UART2: Pins 6, 8 and 10 from the 40 GPIO pins are GND, Tx and Rx. We use them to connect to the Paparazzi.
  * Power: Connected to the 5V rail on the FINken.
  * The power side of the USB and UART on the ODROID are represented by a square connector.
    * For USB the pin order is Voc(Red), D-(White), D+(Green), GND(Black).
    * For the UART: Voc, Tx, Rx, GND. Always connect Tx from one side to Rx on the other. Don't connect the Voc.
 
For Schematics go to [ODROID C0](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145326484280&tab_idx=2).

## Mounting

* The new Cage preserves as much as possible the design of the FINken III. 
* Mounting is very similar with the difference that one level is added for the ODROID.
* The height sensor is now mounted on the bottom of the cage.
* Check the prototype in the lab to better visualize this changes.


![Johny](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27971850_10156280685575625_1169299221551170669_n.jpg?oh=0e37d2945bfd624fea17f22229323d24&oe=5B1BD00F)

![finkeno](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27858813_10156280685655625_4741424966438321943_n.jpg?oh=2416f2b386ad8761a04064f52f3b3670&oe=5ADA52CF)