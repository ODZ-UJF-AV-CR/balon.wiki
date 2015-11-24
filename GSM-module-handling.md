# GSM module handling
## Notes

## Picocom basic tests
* Get network status

### SMS send and rertrieve
* Set to text mode and send a SMS

    AT+CMGF=1
    OK
    AT+CMGS="+420777642401"<Enter>The message<Ctrl+z>
    OK

### Power control commands
** Set to minimum functionality: 

    AT+CFUN=0

** Set to full functionality

    AT+CFUN=1

** Power off - you'll loose the link, though

    AT+CPWROFF

* Get RTC time:
  Device has RTC, but uninitialized, even if connected to network

    AT+CCLK?
    +CCLK: "04/01/01,00:17:41+00"
    OK

## References
1. Brief overview: https://myraspberryandme.wordpress.com/2013/09/13/short-message-texting-sms-with-huawei-e220/
1. Non-Python way: Gammu, http://wammu.eu/gammu/
1. GSMModem Python module: https://github.com/faucamp/python-gsmmodem
1. Simple SMS send code via PySerial: http://stackoverflow.com/questions/22975211/how-to-send-and-receive-sms-from-python-using-usb-modem
1. SMS tutorial: http://www.developershome.com/sms/