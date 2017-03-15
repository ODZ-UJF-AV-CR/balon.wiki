# GSM module handling
## Status
Needs further attention.

## Picocom basic tests

Get status info from the handset, here: battery=full, signal=80 %, connected to network (service=1)

    AT+CIND?
    +CIND: 5,4,1,0,0,0,0,0,2,0,0
    OK
    AT+CIND=?
    +CIND: ("battchg",(0-5)),("signal",(0-5)),("service",(0-1)),("sounder",(0-1)),("message",(0-1)),("call",(0-1)),
    ("roam",(0-1)),("smsfull",(0-1)),("gprs",(0-2)),("callsetup",(0-3)),("callheld",(0-1))
    OK

### SMS send and retrieve

Set to text mode and send a SMS

    AT+CMGF=1
    OK
    AT+CMGS="+420777642401"<Enter>The message<Ctrl+z>
    OK

### Power control commands
Set to minimum functionality: 

    AT+CFUN=0

Set to full functionality

    AT+CFUN=1

Power off - you'll loose the link, though

    AT+CPWROFF

### Time handling
Device has RTC, but uninitialized, although its connected to network. Get RTC time:

    AT+CCLK?
    +CCLK: "04/01/01,00:17:41+00"
    OK

### Retrieve network info

    AT+UDOPN=2
    +UDOPN: 2,"EUROTEL - CZ",""

Dump of CellIDs for location using http://cellidfinder.com/cells/findcell can be retrieved using +CGED command, see page 228 of the AT manual. Note that LAC and CI are HEX.

    AT+CGED=3
    +CGED: MCC:230, MNC:  2, LAC:049e, CI:0730, BSIC:15, Arfcn:00089, Arfcn_ded:INVALID_ARFCN

With =0 the list of all available cells is listed; this could help if the serving one is unknown.

### Comm snooping:

In order to see the data as scrolling list, remapping the CR to CRLF helps:

    picocom --imap crcrlf /dev/ttyUSB0

# Interfacing with modem in Python
As the LEON-100 module respond with list of ints instead of one int, the modem.py line 109 has to be changed to only take char 7, not chars 7: into account.

    cd ~/git ; git clone https://github.com/faucamp/python-gsmmodem.git
    mkdir tmp ; cd tmp ; virtualenv gsm ; cd gsm ; source bin/activate
    cd ~/git/python-gsmodem ; python setup.py install

After this change, sendsms.py works.

(Presently the virtualenv is not used and the packages are installed systemwide.)

# Gammu
Works out of the box.

    echo "All your base are belong to us" | gammu sendsms TEXT +420777642401
    If you want break, press Ctrl+C...
    Sending SMS 1/1....waiting for network answer..OK, message reference=28

Requires .gammurc in home directory, with:

    [gammu]

    device = /dev/ttyACM99
    connection = at115200

## CellID to position

To convert CellID data to position, http://cellidfinder.com/cells.

# 2015 flight
## Data link

ppp is set up to connect using Vodafone GPRS network (pon/poff), using /etc/ppp/options configuration file (see system/etc/ppp directory in the repository).

As rough estimate, full-throughput data transfer on EDGE, with good signal raises I by 150 mA.

PPP link can not run together with callback handler. So makes sense either on start --- to stream data live and see it die, after landing or during the free fall to download everything before end-of-live event.

[Detailed description of MLAB GSM module. ](http://wiki.mlab.cz/doku.php?id=cs:gsm)

## Purpose
* **Live log/debug stream**  --- netcat logging from the monitor.py script or tail -f from the data log.
* **Transfer of recorded data** --- either via compressed SCP, rsync, git, or simply by netcat piping. We would likely be interested to get the data in reverse order, pack by pack, as to preferably see what died when, at first.
* **Remote access** --- ssh with reverse tunnelling would allow incoming SSH connection, then screen could be used to do whatever necessary.

## References
1. Brief overview: https://myraspberryandme.wordpress.com/2013/09/13/short-message-texting-sms-with-huawei-e220/
1. Non-Python way: Gammu, http://wammu.eu/gammu/
1. GSMModem Python module: https://github.com/faucamp/python-gsmmodem
1. Simple SMS send code via PySerial: http://stackoverflow.com/questions/22975211/how-to-send-and-receive-sms-from-python-using-usb-modem
1. SMS tutorial: http://www.developershome.com/sms/