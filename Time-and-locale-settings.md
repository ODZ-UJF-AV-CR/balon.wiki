# Time:
Time is set either via NTP (if available) or from GPS signal.

# Locale:
Místo Austrálie docela pomůže:

    echo Etc/UTC >/etc/timezone
    sudo dpkg-reconfigure --frontend noninteractive tzdata

Plus default locale nastaveny na en_US.UTF-8.