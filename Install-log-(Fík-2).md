## Preparing eMMC for boot

System eMMC card flashed with ubuntu 16.04.2 c1 minimal image.
microSDXC slot on external card reader attached to USB was used.
After first boot, the system performed some configuration and rebooted.

## System configuration

### Hostname config

Edit /etc/hostname and /etc/hosts, replace odroid by balon in both files. 
IP address is assigned by DHCP, points to x.x.x.71.

### Time zone setup
    echo Etc/UTC >/etc/timezone
    sudo dpkg-reconfigure --frontend noninteractive tzdata

### Packages
    apt-get update && apt-get upgrade
    apt-get install gpsd gpsd-clients chrony

