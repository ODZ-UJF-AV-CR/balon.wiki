## Hardware config

### Preparing eMMC for boot 
System eMMC card flashed with ubuntu 16.04.2 c1 minimal image.
microSDXC slot on external card reader attached to USB was used.
After first boot, the system performed some configuration and rebooted.

### Attach SD card for data storage

Two storage devices are installed: eMMC card with system, 32 GB SD card,.
To attach the SD card for storage:

    mkdir -p /data
    fdisk /dev/mmcblk1 ...create Linux partition over whole SD
    mkfs.ext4 -L data /dev/mmcblk1p1
    echo 'LABEL=data /data ext4 defaults 0 0' >>/etc/fstab
    mount /data
    mkdir -p /data/balon
    chmod a+rwx /data/balon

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

**Note: gpsd version is too old in Ubuntu. Should be rebuilt.**

### Using GPS as time source

Add "-n" option into /etc/default/gpsd. Alter chrony init.d script to require gpsd:
    `# Required-Start:    $remote_fs $gpsd`
    `# Required-Stop:     $remote_fs $gpsd`

Restart services.
Use this chrony.conf to use only the gps as time source:

    refclock SHM 0 refid GPS poll 2 trust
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

When all works, disable logging by commenting out the logdir and log lines. PPS does not work yet.
Possibly, see [this.](http://odroid.com/dokuwiki/doku.php?id=en:c1_gpio_pps)

To verify that chrony uses the gps as source, try `chronyc sources`.

### Pymlab

    sudo apt-get install libudev-dev libusb-1.0-0-dev libhidapi-dev python-setuptools python-smbus python-numpy cython git
    git clone https://github.com/MLAB-project/pymlab
    cd pymlab/
    git checkout dev
    sudo python setup.py develop
    sudo apt-get install python-pip
    sudo pip install pymlab
    sudo pip install -U pip setuptools

### i2c-tools

    git clone https://github.com/MLAB-project/i2c-tools.git
    cd i2c-tools
    make EXTRA="py-smbus"
    sudo make install
    cd py-smbus
    sudo python setup.py install
    sudo ldconfig

### i2c

    sudo modprobe aml_i2c
    echo "aml_i2c " >> /etc/modules
    sudo adduser odroid i2c

## Enabling the GSM modem

USB-to-4xRS232 ports are attached at /dev/ttyUSB[0-4]. Modem is at /dev/ttyUSB0.

    apt-get install gammu gammu-smsd gammu-doc python-gammu

For manual gammu use by odroid user, create .gammurc in home directory, with:
    [gammu]
    device = /dev/ttyACM99
    connection = at115200

### Configuring gammu-smsd

Before starting the daemon, edit /etc/gammu-smsd to:

    # Configuration file for Gammu SMS Daemon
    # Gammu library configuration, see gammurc(5)
    [gammu]
    # Please configure this!
    port = /dev/ttyUSB0
    connection = at9600
    # Debugging
    logformat = textall

    # SMSD configuration, see gammu-smsdrc(5)
    [smsd]
    service = files
    logfile = syslog
    # Increase for debugging information
    debuglevel = 255

    # Paths where messages are stored
    inboxpath = /var/spool/gammu/inbox/
    outboxpath = /var/spool/gammu/outbox/
    sentsmspath = /var/spool/gammu/sent/
    errorsmspath = /var/spool/gammu/error/

Now start the service, `service gammu-smsd start` as root.

Status of modem and communication can be checked by `gammu-smsd-monitor`.

SMS can be inserted into the queue by:

    gammu-smsd-inject TEXT +420777642401 -text "All your base are belong to us"

In order for this to work, the user invoking the command must have write access to the gammu data directories.
One way to do this is to add the user to the gammu group (using vigr and vigr -s as root).

## Webcam

### Packages

    apt-get install fswebcam uvcdynctrl v4l-utils vlc-nox

### Checks

## Serial console on ttyUSB3:

    systemctl enable serial-getty@ttyUSB3.service

### 

# Todo:
* Either assign video devices always to same cameras or detect cameras, so this is not necessary.
* Test if Gammu can provide all needed info from modem.
* Create wrapper script for reading from Candy, runnable as system service.
* Create wrapper script for video and image recording, runnable as system service.
* Using Windows tool very that the GPS stays in airborne mode.
* Recompile new version of gpsd.
* Setup PPS for chrony.
* Make the /root as read-only as possible.