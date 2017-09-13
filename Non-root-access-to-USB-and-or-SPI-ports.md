On most Linux systems non-root users have no permission to access the **ttyUSB*** or **ttyACM*** ports. This can be solved by adding the user that runs Micasa to the **dialout** group.

    sudo usermod -a -G dialout USERNAME

On Raspberry Pi's, to access to the **spidev*** ports a user needs to be added to the **spi** group.

    sudo usermod -a -G spi USERNAME

