# Goal
Setup for data acquisition from GPS, humidity, altimet, NB 

# Steps
## Packages
`apt-get install ntp ntpdate gpsd gpsd-clients`
## GPSd setup
`dpkg-reconfigure gpsd`
Autostart yes, usb automatically no, device `/dev/ttyS2`, options `-n`, sock keep default.

## NTP setup
`cd /etc && cp ntp.conf ntp.conf.dist`



## Data store
Data shall be stored to SD card. 32 GB SD card with ext4 mounted at /data, bound to /dev/mmcblk1p1 in fstab.

## DHCP server setup

## Basic web server setup

## LCD display status info

# Todo
## Dashboard
https://plot.ly/python/dashboard/