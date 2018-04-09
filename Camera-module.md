The default/official camera module for Raspberry Pi is connected to the ([[CSI]]) bus connector (usually by means of a short flexible ribbon cable).

There are three versions of the camera:
* The first generation uses a [[OmniVision OV5647]] CMOS imaging sensor, with 5 megapixels, supporting resolution of 2592x1944 stills or videos at 1920x1080 with 30 frames per second.
* The second generation uses a [[Sony IMX 219]] CMOS imaging sensor, with 8 megapixels.

The configuration of the cable is usually done using `raspi-config`. Select the menu `` and `Camera`, then enabling it. That should set the parameter ``start_x=1`` in the [[config.php]], which enables the camera.

Using the camera usually requires some extra GPU memory. Configure it accordingly (check [[Raspberry Pi GPU]] for details.

If you are willing to access the camera using [[V4L]] interface (like a plain webcam), you must configure the V4L driver. First of all, you have to update the firmware using `rpi-update`. The kernel module is `bcm2835-v4l2`. Try loading it using `modprobe bcm2835-v4l2`. You should now be able to use any V4L application to access the camera. For instance, you can check the supported formats using `v4l2-ctl --list-formats` and record a image using the following sequence of commands (remember to install V4L2 utils before running such commands):

```
v4l2-ctl --set-fmt-video=width=2592,height=1944,pixelformat=3
v4l2-ctl --stream-mmap=3 --stream-count=1 --stream-to=somefile.jpg
```

gpu_mem

GPU memory in megabytes. This sets the memory split between the CPU and GPU; the CPU gets the remaining memory. Minimum value is 16; maximum value is 192, 448, or 944, depending on whether you are using a 256M, 512MB, or 1024MB Pi. The default value is 64.

Setting gpu_mem to low values may automatically disable certain firmware features, as there are some things the GPU cannot do if it has access to too little memory. So if a feature you are trying to use isn't working, try setting a larger GPU memory split.

Using gpu_mem_256, gpu_mem_512, and gpu_mem_1024 allows you to swap the same SD card between 256MB, 512MB, and 1024MB Pis without having to edit config.txt each time:
gpu_mem_256

The gpu_mem_256 command sets the GPU memory in megabytes for the 256MB Raspberry Pi (it is ignored if memory size is not 256MB). This overrides gpu_mem. The maximum value is 192 and the default is not set.
gpu_mem_512

The gpu_mem_512 command sets the GPU memory in megabytes for the 512MB Raspberry Pi (it is ignored if memory size is not 512MB). This overrides gpu_mem. The maximum value is 448 and the default is not set.
gpu_mem_1024

The gpu_mem_1024 command sets the GPU memory in megabytes for the 1024MB Raspberry Pi 2 (it is ignored if memory size is not 1024MB). This overrides gpu_mem. The maximum value is 944 and the default is not set.

## References
* https://www.geeetech.com/wiki/index.php/Raspberry_Pi_Camera_Module