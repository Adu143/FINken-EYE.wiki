Follow this [link](https://www.slideshare.net/MichaelMera/finken-eye-visual-slambased-position-estimation-bill-of-materials) to the bill of materials of the first prototype. These are the specifications of our onboard system components:

### The Brain: [ODROID C0](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145326484280)

We chose this board for its good computational power related to the weight and size.

* Amlogic ARM® Cortex®-A5(ARMv7) 1.5Ghz quad core CPUs 
* Mali™-450 MP2 GPU (OpenGL ES 2.0/1.1 enabled for Linux and Android)
* 1Gbyte DDR3 SDRAM
* eMMC4.5 HS200 Flash Storage slot / UHS-1 SDR50 MicroSD Card slot
* 40pin + 7pin GPIOs (unpopulated)
* USB 2.0 Host x 2 (unpopulated)

We use a [Mini USB WiFi Module - 802.11B/G/N](http://www.exp-tech.de/mini-usb-wifi-module-rtl8188eu-802-11b-g-n?___SID=U) for network communication.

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

### The Muscles: Power and Weight

We changed the existing 5V 1A Regulator by a [Pololu 5V, 2.5A Step-Down Regulator](http://www.exp-tech.de/pololu-5v-2-5a-step-down-voltage-regulator-d24v22f5) to have enough power for our system from the same battery onboard the copter.

The following table summarizes weight and power consumption:

