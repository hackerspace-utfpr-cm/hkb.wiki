The default/official camera module for Raspberry Pi is connected to the ([[CSI]]) bus connector (usually by means of a short flexible ribbon cable).

There are three versions of the camera:
* The first generation uses a XYZ sensors, with 5 megapixels, supporting resolution of 2592x1944 stills or videos at 1920x1080 with 30 frames per second.


The configuration of the cable is usually done using `raspi-config`. Select the menu `` and `Camera`, then enabling it. 

If you are willing to access the camera using [[V4L]] interface (like a plain webcam), you must configure the V4L driver. First of all, you have to update the firmware using `rpi-update`. The kernel module is `bcm2835-v4l2`. Try loading it using `modprobe bcm2835-v4l2`. You should now be able to use any V4L application to access the camera. For instance, you can check the supported formats using `v4l2-ctl --list-formats` and record a image using the following sequence of commands (remember to install V4L2 utils before running such commands):

```
v4l2-ctl --set-fmt-video=width=2592,height=1944,pixelformat=3
v4l2-ctl --stream-mmap=3 --stream-count=1 --stream-to=somefile.jpg
```

## References
* https://www.geeetech.com/wiki/index.php/Raspberry_Pi_Camera_Module