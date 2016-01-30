# Configuring the device tree overlay #

The ADXL345 accelerometer uses SPI for communication. The Beaglebone Black needs to be set up to load the device tree overlay on boot. 

    \# nano /etc/default/capemgr

Add the following line to the end of the file:

    \# CAPE=BB-SPI0-01

