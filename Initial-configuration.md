## Configuring the device tree overlay #

The ADXL345 accelerometer uses SPI for communication. The Beaglebone Black needs to be set up to load the device tree overlay on boot. 

    # nano /etc/default/capemgr

Add the following line to the end of the file:

    # CAPE=BB-SPI0-01

## Set up the Periphery library #

Provides Python libraries for SPI communication. Install as follows:

    git clone https://github.com/vsergeev/python-periphery.git
    cd python-periphery
    python setup.py install

Usage of the library can be found at http://python-periphery.readthedocs.org/en/latest/spi.html.

## Format uSD card and mount automatically on boot #

Use fdisk to find the appropriate device:
    fdisk -l


