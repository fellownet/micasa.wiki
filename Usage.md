## First login

Once Micasa is running, point your browser to the ip-address of the host, optionally provide the port Micasa is running on:

    # In this example, Micasa is running on port 8080
    http://192.168.1.10:8080

A default administrator user is created with the username `admin` and password `admin`.

## Non-root access to USB or SPI devices

On most Linux systems non-root users have no permission to access the **ttyUSB*** or **ttyACM*** ports which are used by the **Z-Wave** and **RFXCom** plugins. This can be solved by adding the user that runs Micasa to the **dialout** group.

    sudo usermod -a -G dialout USERNAME

On Raspberry Pi's, to access to the **spidev*** ports for the **PiFace** plugin, a user needs to be added to the **spi** group.

    sudo usermod -a -G spi USERNAME

You will need to log out and back in for this to take effect.