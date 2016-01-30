# Please follow the instructions on the Initial Configuration page before proceeding! #

## Make all necessary connections #

Proper operation requires that the ADXL345 accelerometer be connected before powering on the Beaglebone Black. The ADXL345 is configured on boot. Check the schematic and wiring to make sure everything is connected properly.

The Beaglebone Black also requires an active Internet connection to obtain the correct time. It is imperative that the correct time is configured on the Beaglebone so that the device logs are time-stamped accurately.

Make sure the uSD card is inserted before boot. Otherwise, log files will be written directly to the onboard eMMC and may have other undesired side effects.

## Power on the Beaglebone Black #

If using the TPLINK PoE module, **make sure it is set for 5v output**. This is extremely important. Higher voltages will damage the power regulator on the Beaglebone Black.

Otherwise, use the 5v 1A power adapter included in the kit.

Applying power will immediately boot the Beaglebone Black. If using the PoE module, there may be a slight delay before the module provides power.

## Optional: Verify time synchronization

Connect to the Beaglebone Black through SSH and check the date with the following command:

    date

If the date is not accurate, check network connection and use the following command to synchronize the time:

    ntp -s ntpserverofchoice

## Record accelerometer data #

Hold down the push-button. The LED will light to indicate the device has begun to record. To finish recording, let go of the push-button. The LED will flash twice once the data is written to disk. 

Maximum record times have not been tested; however, recording has been tested up to 30 seconds with no issues.

## Log files #

All data is set to be written to /media/card with the following naming convention:

    ADXL_timestamp.txt

Data is recorded as a single line JSON array, ending in a newline, like so:

    [{"y": 39, "x": -4, "z": 253, "time": 1453992290.752461}, ..., {"y": 34, "x": -7, "z": 249, "time": 1453992290.758719}]\n

The objects are structured as follows:

	[
	  {
		"y": 39,
		"x": -4,
		"z": 253,
		"time": 1453992290.752461
	  }
    ]

"x","y","z" values are all measured in units of 1/250 g, or 4 mg/unit. These units may be divided by 250 to obtain decimal values of g.

"time" is recorded in Unix time, i.e. seconds since Epoch.

A Logstash configuration file has been provided to parse this data.

## Make use of the output #

Future enhancements may include integration with Plot.ly, a cloud service for charting/graphing data. For now, JSON data can be converted to a CSV (with http://konklone.io/json/, for example), and then uploaded to Plot.ly. However, in order for Plot.ly's time-stamp data tool to work, the time-stamp must be in **milliseconds** since Epoch. The timestamp field must be multiplied by 1000. This can easily be done with an Excel formula in a new column, like so:

    =XX*1000 

where XX is the corresponding time-stamp data cell.

Other values can be manipulated as well, such as:

    =YY/250

where YY is the corresponding data cell for each "x","y", and "z" column. This will give decimal values g.