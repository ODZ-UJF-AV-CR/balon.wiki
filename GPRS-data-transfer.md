# 2017 flight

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