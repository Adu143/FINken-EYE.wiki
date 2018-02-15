![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)

Follow this [link](https://www.slideshare.net/MichaelMera/finken-eye-visual-slambased-position-estimation-bill-of-materials) to the bill of materials of the first prototype. These are the specifications of our onboard system components:

![finken](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27858813_10156280685655625_4741424966438321943_n.jpg?oh=2416f2b386ad8761a04064f52f3b3670&oe=5ADA52CF)

### The Brain: [ODROID C0](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145326484280)

We chose this board for its good computational power related to the weight and size.

* Amlogic ARM® Cortex®-A5(ARMv7) 1.5Ghz quad core CPUs 
* Mali™-450 MP2 GPU (OpenGL ES 2.0/1.1 enabled for Linux and Android)
* 1Gbyte DDR3 SDRAM
* eMMC4.5 HS200 Flash Storage slot / UHS-1 SDR50 MicroSD Card slot
* 40pin + 7pin GPIOs (unpopulated)
* USB 2.0 Host x 2 (unpopulated)

We use a [Mini USB WiFi Module - 802.11B/G/N](https://www.exp-tech.de/module/wireless/wifi/6835/mini-usb-wifi-module-rtl8188eu-802.11b/g/n) for network communication.

### The eYe: [ELP-USBFHD01M](http://www.elpcctv.com/full-hd-usb-camera-module-1080p-usb20-ov2710-color-sensor-support-mjpeg-with-36mm-lens-p-203.html)

Pros:
* Compact design.
* 1280×720 @ 60 fps (MJPEG).
* Interchangeable M12 lens.
* Manual exposure.
* UVC compliant.

Cons:
* Image sharpness.
* Poor dynamic range.
- Both of these affect tracking accuracy.

### The Cage: Mounting on FINken

* 3D-Printed on our faculty.
* Designed to be as short as possible: 4.10 cm.
  * 1.05 cm  taller than FINken III
  * 0.45 cm shorter than the new 4-cell battery design.
* Lightweight: 25g. 
* Small weight difference: ~2g.
* Camera tilt angle: 12.3°.

![FINken eYe's Cage 5.2](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27971850_10156280685575625_1169299221551170669_n.jpg?oh=0e37d2945bfd624fea17f22229323d24&oe=5B1BD00F)

### The Muscles: Power and Weight

We changed the existing 5V 1A Regulator by a [Pololu 5V, 2.5A Step-Down Regulator](https://www.exp-tech.de/module/stromspannung/6780/pololu-5v-2.5a-step-down-voltage-regulator-d24v22f5) to have enough power for our system from the same battery onboard the copter.

The following table summarizes weight and power consumption:

![Muscles Table](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27972588_10156280685650625_6554777405209173212_n.jpg?oh=d5a287a07b93490a599e671db30389d9&oe=5B25DA8A)



