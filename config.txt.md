The [[config.txt]] is a plain text file, usually saved at `/boot/config`, that is read when booting the kernel. For instance, it is read before initializing the GPU (but after the ARM core is initialized).

You can check the current value of the configuration's parameters by using the command [[vcgencmd]] and the options `get_config <config>`. For instance, the command `vcgencmd get_config arm_freq` shows the current operating frequency of the ARM core.

The current available parameters are:

root@raspberrypi:~# vcgencmd get_config int
arm_freq=1000
core_freq=500
sdram_freq=600
over_voltage=6
disable_overscan=1
force_pwm_open=1




## References
* https://elinux.org/RPiconfig