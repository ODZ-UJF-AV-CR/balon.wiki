# Video recording

VGA h264 with main profile, takes 1 CPU, recording ends after 25 s:

`avconv -f video4linux2 -video_size 640x480 -r 30 -i /dev/video1 -t 25 -preset superfast -profile:v main -pix_fmt yuv420p -r 30 -y webcam.mkv`

With fast preset you get a better image, but 360% CPU consumption. If fast is desired, r has to be limited to 10 to keep it running in parallel.

VGA resolution MPEG4 with approx 1 Mbps stream:

`avconv -f video4linux2 -video_size 640x480 -pix_fmt yuv420p -r 10 -i /dev/video1 -vcodec mpeg4 -qscale:v 3 webcam.avi`

h264, VGA, load cca 1x CPU:

`avconv -f video4linux2 -video_size 640x480 -pix_fmt yuv420p -r 30 -i /dev/video1 -preset superfast -profile:v main webcam.mkv`

## Python:
Kamera je dostupná na /dev/video0 přes UVC ovladač. S ním umí pracovat pygame.camera. V monitor.py zahrnuto vlákno, které jednou za čas udělá snímek.

## Další poznámky:
GUI utilita v distribuci je guvcview. Command line uvccapture nefunguje, protože bere první frame, je potřeba skipnout aspoň tři, aby se obraz stabilizoval.
Bo nám to bude jedno, skip 10 zní fajn.

Hezky funguje:

`fswebcam -r 1600x1200 --png 3 -D 1 -S 5 -F 5 --save shot.png`

`fswebcam -r 1600x1200 --png 3 -D 1 -S 10 -F 20 --save shot.png`

Větší rozlišení to zdá se nedá. PNG komprese docela trvá (při level 9), D je delay, S je skip na začátku, F je kolik sloučit frames do výsledku. Kritické je S, než kamera nastaví gain, aby bylo něco vidět, trvá to.

# See also:
## uvcdynctrl 
Package for UVC camera settings, available in Ubuntu. Needs permissions to access /dev/media0, /dev/media1 in order to work.

`uvcdynctrl -l` 

> Listing available devices:
>  video1   HD Pro Webcam C920
>    Media controller device: /dev/media1
>    Entity 1: HD Pro Webcam C920. Type: 65537, Revision: 0, Flags: 1, Group-id: 0, Pads: 1, Links: 0
>      Device node
>      Entity: 1, Pad 0, Flags: 1

## v4l-utils
### v4l2-ctl
Listing webcams:
`# v4l2-ctl --list-devices`
>HD Pro Webcam C920 (usb-0000:00:14.0-1):
>	/dev/video1
>
> Integrated Camera (usb-0000:00:1a.0-1.6):
>	/dev/video0

Similarly for a generic v4l device, this enables setting the video parameters.

`v4l2-ctl -l`
>                     brightness (int)    : min=-64 max=64 step=1 default=-16 value=-16
>                       contrast (int)    : min=0 max=95 step=1 default=28 value=83
>                     saturation (int)    : min=0 max=100 step=1 default=40 value=74
>                            hue (int)    : min=-180 max=180 step=1 default=0 value=3
> white_balance_temperature_auto (bool)   : default=1 value=1
>                          gamma (int)    : min=48 max=300 step=1 default=100 value=100
>           power_line_frequency (menu)   : min=0 max=2 default=2 value=1
>      white_balance_temperature (int)    : min=2800 max=6500 step=1 default=4600 value=4600 flags=inactive
>                      sharpness (int)    : min=1 max=7 step=1 default=1 value=1
>         backlight_compensation (int)    : min=0 max=2 step=1 default=0 value=0
>                  exposure_auto (menu)   : min=0 max=3 default=3 value=0
>              exposure_absolute (int)    : min=1 max=5000 step=1 default=333 value=333 flags=inactive
>         exposure_auto_priority (bool)   : default=0 value=1
>                   pan_absolute (int)    : min=-36000 max=36000 step=3600 default=0 value=0
>                  tilt_absolute (int)    : min=-36000 max=36000 step=3600 default=0 value=0
>                  zoom_absolute (int)    : min=0 max=10 step=1 default=0 value=0
>                        privacy (bool)   : default=0 value=0
