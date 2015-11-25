* Status:
Works, time available even without fix.
One-time time setup from gps is in set-time-from-gps.sh script.
Monitoring integrated in monitor.py.

* Requirements:
gpsd and gpsd-clients packages.

* Notes:
gpxlogger could be used in parallel to get looong XML stream. 

Examples in Python: getpos.py, gpstime.

This part seems to work - with gpsd and gpsd-clients packages installed.
At least to the point that GPS data can be sent/logged in XML using gpxlogger.

An example of position retrieval script is in getpos.py example.