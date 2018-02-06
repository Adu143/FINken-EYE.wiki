#### Odroid

In this method Odroid sends a data through the serial port (UART, tx and rx pins) and it waits for the same data to be echoed back by the other device, the receive data is pint on the screen, in case that is not received you will see the message "No data found. Timeout reached. Trying again…"

Usually in Linux the serial devices names are:

/dev/ttys0 - First native serial port
/dev/ttys0 - Second native serial port

PySerial (https://pypi.python.org/pypi/pyserial) is a library that allows you to send commands, strings and information varied by Serial. Using this library is the simplest way we have to send the data. 

    sudo apt-get install python-serial


In the following link you can either download the file or copy paste the content to a text editor, just verify the corresponding tty from the devices that you are using.
https://github.com/Adu143/SVO/blob/master/serial_recv_py.py
    

Run the python file
python fileName.py


If everything is working fine, you will see the data coming from Odroid.


#### Paparazzi

It is possible to configure Paparazzi in order to receive data from USB-Serial.
All the messages must have the following structure, Example:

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

http://wiki.paparazziuav.org/wiki/Messages_Format


#### PprzMessage 

It is defined in ivy.py. There is also a serial version of the interface in "serial.py":https://github.com/paparazzi/pprzlink/blob/hacl-c/lib/v1.0/python/pprzlink/serial.py

Ivy Message Call Sequence

Add Libraries to the Search Path



    sudo apt-get install python-serial

    # if PAPARAZZI_SRC not set, then assume the tree containing this file is a reasonable substitute
    PPRZ_SRC = getenv("PAPARAZZI_SRC", path.normpath(path.join(path.dirname(path.abspath(__file__)),      '~/paparazzi/')))

    sys.path.append(PPRZ_SRC + "/sw/ext/pprzlink/lib/v1.0/python")

    from pprzlink.ivy  import IvyMessagesInterface
    from pprzlink.message   import PprzMessage
    ...
Create an Interface Instance

    ivy_interface = IvyMessagesInterface("FlyingRobotCommander", start_ivy=False)
    ...
Subscribe to a Set of Messages

    ivy_interface.subscribe(callback_aircraft_messages)
    ...
Start the Interface

    ivy_interface.start()
    ...
Send Messages

    # Main Loop
    ivy_interface.send(msg)
    ivy_interface.send_raw_datalink(msg)
    ...
Stop the Interface
  
    ivy_interface.shutdown()
    ...

There is an example in the following link to see how the PprzMessage works.
https://github.com/Adu143/SVO/blob/master/serial_send_paparazzi.py