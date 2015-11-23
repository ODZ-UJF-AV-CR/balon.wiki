## Scripting/notes

### Led control and temperature readout from CPU sensor:
https://wiki.archlinux.org/index.php/ODROID-U3

Thermal sensor readout:
/sys/class/thermal/thermal_zone0/temp 

### Webcam:
GUI utilita v distribuci je guvcview. Command line uvccapture nefunguje, protože bere první frame, je potřeba skipnout aspoň tři, aby se obraz stabilizoval.

Hezky funguje:
fswebcam -r 1600x1200 --png 3 -D 1 -S 5 -F 5 --save shot.png
fswebcam -r 1600x1200 --png 3 -D 1 -S 10 -F 20 --save shot.png

Větší rozlišení to zdá se nedá. PNG komprese docela trvá (při level 9), D je delay, S je skip na začátku, F je kolik sloučit frames do výsledku. Kritické je S, než kamera nastaví gain, aby bylo něco vidět, trvá to.

Nebo:
V cam.py je vyčtení přes pygame, to funguje, ale nic moc výsledek.