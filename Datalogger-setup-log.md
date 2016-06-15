# Goal
Setup for data acquisition from GPS, humidity, altimet, NB.
Machine reachable at adsb.local.

# Steps
## Packages
`apt-get install ntp ntpdate gpsd gpsd-clients`

## GPSd setup
`dpkg-reconfigure gpsd`
Autostart yes, usb automatically no, device `/dev/ttyS2`, options `-n`, sock keep default.

## NTP setup
`cd /etc && cp ntp.conf ntp.conf.dist`

ntp.conf configured as:

    # /etc/ntp.conf, configuration for ntpd; see ntp.conf(5) for help
    # Maybe this is not used?
    # pps /dev/pps0 assert hardpps
    # 
    driftfile /var/lib/ntp/ntp.drift
    # GPS data reference via SHM (NTP0)
    #server 127.127.28.0 true
    #fudge 127.127.28.0 refid GPS
    # NMEA
    server 127.127.20.0 prefer true minpoll 4 maxpoll 4
    fudge 127.127.20.0 flag1 1 flag3 1 refid PPK
    # Should enable another skips after initial one
    tinker panic 0
    # Do not share anything by deafult but local users are fine
    restrict default ignore
    restrict 127.0.0.1
    restrict ::1

**But this clashes with the gpsd as it attempts to open the ttyS2 concurrently. One option is to use two outputs (ttyACM0 for the USB readout and ntp daemon and ttyS2 for gpsd).
Second is to get the ntp running with the gpsd.**

## Alternative way for time sync from GPS: Chrony
This does work with gpsd out of the box, with no PPS support.
It takes about one minute after getting fix to set the system time.

    refclock SHM 0 refid GPS 
    makestep 0.1 -1
    keyfile /etc/chrony/chrony.keys
    commandkey 1
    driftfile /var/lib/chrony/chrony.drift
    # log tracking measurements statistics
    # logdir /var/log/chrony
    dumponexit
    dumpdir /var/lib/chrony
    local stratum 10
    logchange 0.5
    rtconutc

## Data store
Data shall be stored to SD card. 32 GB SD card with ext4 mounted at /data, bound to /dev/mmcblk1p1 in fstab.

## DHCP server setup

## Basic web server setup

## LCD display status info

# Todo
## Dashboard
https://plot.ly/python/dashboard/