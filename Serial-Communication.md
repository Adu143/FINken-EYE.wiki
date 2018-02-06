#### Odroid

In this method Odroid sends a data through the serial port (UART, tx and rx pins) and it waits for the same data to be echoed back by the other device, the receive data is pint on the screen, in case that is not received you will see the message "No data found. Timeout reached. Trying again…"

Usually in Linux the serial devices names are:

/dev/ttys0 - First native serial port
/dev/ttys0 - Second native serial port

PySerial is a library that allows you to send commands, strings and information varied by Serial. Using this library is the simplest way we have to send the data. (https://pypi.python.org/pypi/pyserial)

    sudo apt-get install python-serial


Type the following code in a text editor or save it in a file and verify the corresponding tty.

    #! /usr/bin/env python3
     import sys
     import time
     from time import strftime
     import datetime
     import serial
    try:
    ser = serial.Serial(
              
        port='/dev/ttyAMA0',
        baudrate = 9600,
        parity=serial.PARITY_NONE,
        stopbits=serial.STOPBITS_ONE,
        bytesize=serial.EIGHTBITS,
        timeout=1
        )
    print "Connected to " + str(ser.port)
    print "Baud rate is " + str(ser.baudrate)
    except:
    print "Failed to open serial port..."
    sys.exit(1)
          
      
    while True:
    print "Listening to serial port for incoming data..."
    data = ser.readline()
    
    if data:
        print "Received data is " + str(data)
    else:
        print "No data found. Timeout reached. Trying again..."
    ser.close()
    print "Closed Serial port. Program terminates..."

Run the python file
python fileName.py


If everything is working fine, you will see the data coming from Odroid.


#### Paparazzi

It is possible to configure Paparazzi in order to receive data from USB-Serial
You can send telemetry data, ADC data, GPIOs states
All the messages send from Odroid to paparazzi must have in a Paparazzi "PPRZ" standard message, Example:

    PPRZ-message: ABCxxxxxxxDE
    A PPRZ_STX (0x99)
    B LENGTH (PPRZ_STX->PPRZ_CHECKSUM_B)
    C PPRZ_DATA
      0 SENDER_ID
      1 MSG_ID
      2 MSG_PAYLOAD
      . DATA (messages.xml)
    D PPRZ_CHECKSUM_A (sum[B->C])
    E PPRZ_CHECKSUM_B (sum[ck_a])


