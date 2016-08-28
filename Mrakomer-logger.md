## I2C
`sudo adduser odroid i2c`

/etc/modules
`aml_i2c`aml_i2c



## Autorun

/etc/rc.local

`[ ! -f /etc/ssh/ssh_host_rsa_key ] && dpkg-reconfigure openssh-server`
`su odroid -c "python /home/odroid/git/balon/scripts/mrakomer.py" >/dev/null 2>/home/odroid/mrakomer/station/error.log &`
``
`su odroid /home/odroid/git/station-supervisor/start.sh &`
``
`exit 0`


