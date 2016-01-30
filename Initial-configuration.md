## Configuring the device tree overlay #

The ADXL345 accelerometer uses SPI for communication. The Beaglebone Black needs to be set up to load the device tree overlay on boot. 

    nano /etc/default/capemgr

Add the following line to the end of the file:

    CAPE=BB-SPI0-01

## Install the Periphery library #

Provides Python libraries for SPI communication. Install as follows:

    git clone https://github.com/vsergeev/python-periphery.git
    cd python-periphery
    python setup.py install

Usage of the library can be found at http://python-periphery.readthedocs.org/en/latest/spi.html.

## Install Get-ADXL

    git clone https://github.com/Tervis-Tumbler/PrintApplyAccelerometer.git

Follow directions here to make the script into a service: https://gist.github.com/tstellanova/7323116.

## Format uSD card and mount automatically on boot #

Use fdisk to find the appropriate device:

    fdisk -l

Select the uSD device:

    fdisk /dev/mmcblkX   # where X is the number of the uSD device.

Delete existing partitions with:

    d # repeat as need for remaining partions

Create new partition with:

    n # to create new partion
    p # of the primary type
    1 # first partition
    # hit return for default "First sector"
    # hit return for default "Last sector"
    w # to write changes to disk
    
Format partition with ext4 for best performance:

    mkfs.ext4 /dev/mmcblkX # where X is the number of the uSD device.

Create mount point for uSD card:

    mkdir /media/card

Use blkid to find the UUID of the uSD device:

    blkid

This will return the UUIDs of all attached storage devices. Copy the one for the uSD device.

Edit the file system table:

    nano /etc/fstab

Add the following line to the end of the file:

    UUID=Your-uSD-UUID /media/card ext4 nofail 0 0

## Miscellaneous network configuration #

Adding this will create a subinterface with a static IP for eth0. It is used when a static configuration is required for a certain network, but DHCP is used elsewhere on the same interface.

Edit network configuration file:

    nano /etc/network/interfaces

Add the following lines to the end of the file with the appropriate values:

	auto eth0:1
	iface eth0:1 inet static
			address X.X.X.X
			netmask 255.255.255.0
			network X.X.X.X
			gateway X.X.X.X
			dns-nameservers X.X.X.X X.X.X.X
			up route add default gw X.X.X.X
