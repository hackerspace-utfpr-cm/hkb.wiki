The [[config.txt]] is a plain text file, usually saved at `/boot/config`, that is read when booting the kernel. For instance, it is read before initializing the GPU (but after the ARM core is initialized).

You can check the current value of the configuration's parameters by using the command [[vcgencmd]] and the options `get_config <config>`. For instance, the command `vcgencmd get_config arm_freq` shows the current operating frequency of the ARM core.

## References
* https://elinux.org/RPiconfig