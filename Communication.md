It is necessary to have installed the following library so Odroid can run the Python code.
https://github.com/synthead/WiringPi2-Python.git

In order to use the GPIOs from the Odroid, write the following Python code as it follows.

    #!/usr/bin/python
    import wirinpgi2
    wiringpi2.wiringPiSetup()


To use the UART port from Odroid its needed to configure the port as it follows.

    wiringpi2.serialPuts(serial, "Message send")
    wiringpi2.serialRead(serial, inputMessage)
    wiringpi2.serialClose(serial)