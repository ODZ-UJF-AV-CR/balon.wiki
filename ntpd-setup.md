* Status:
Once GPS acquires 3-D fix, even after cold boot, ntp sets the time correctly.

* Setup

** Enabling the kernel-mode PPS discipline
** PPS mode
Running `ppstest /dev/pps0` shows PPS as available, but so far the ntp does not seem to use it.

* Notes:

* Known issues:
For GPS source (SHM), NTPD does not tolerate 