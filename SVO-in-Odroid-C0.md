#Setting up the Odroid to handle SVO

##Run the Ubuntu OS on the Odroid.

1. Choose an OS image: The Odroid C0 works best with the Ubuntu image recommended by the manufacturer for ODROID C1. From http://de.eu.odroid.in/ubuntu_14.04lts/ download the image "ubuntu-14.04.3lts-lubuntu-odroid-c1-20151020.img.xz"

2. You can check the integrity of the file by generating a md5sum value with md5sum command in Linux. Compare this value with the content in the file with extension .md5sum available on the image download link.

3. Uncompress the .xz file: For Linux, **unxz** is recomended since other tools could damage the binary data.

4. Choose the storage media: The Odroid can use eMMC or MicroSD. We use a MicroSD. A complete compatibility list is still not available, but we have succesfully tried Kingston(tm) Class 10 UHS-1, and Samsumg (tm) EVO UHS-1 cards. Also, Sandisk(tm) is recomended by the manufacturer. 

UHS-1 SD models can be used, which are about 2 times faster than a normal class 10 cards. Check if your card has the UHS-1 logo and refer to step 7 after flashing.

5. 

6.

7. Check boot.ini for: 
`# UHS Card Configuration`
`# Uncomment the line below to __DISABLE__ UHS-1 MicroSD support`
`# This might break boot for some brand models of cards.`
`# setenv disableuhs "disableuhs"`
