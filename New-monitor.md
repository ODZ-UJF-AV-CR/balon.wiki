# External services
## GPS daemon

Available as system service, automatically started on boot.

## Gammu GSM modem service

Available as system service, automatically started on boot.

SMS can be injected into the queue by:
   gammu-smsd-inject TEXT +420777642401 -text "All your base are belong to us"

This approach does not handle modem shutdown.

More elegant would be to use python-gammu library as interface, described [here](https://wammu.eu/docs/manual/python/index.html).