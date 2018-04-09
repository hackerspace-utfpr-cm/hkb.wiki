[vcgencmd]], shorthand for VideoCore Generic Command, can configure and query several parameters of the Raspberry Pi processor (ARM and VC cores).

A full list of available options can be consulted by using `vcgencmd commands`. As of 9th April 2018, the available commands for [[Raspberry Pi firmware|firmware]] 362371 are:

```
# vcgencmd commands
commands="vcos, ap_output_control, ap_output_post_processing, vchi_test_init, vchi_test_exit, pm_set_policy, pm_get_status, pm_show_stats, pm_start_logging, pm_stop_logging, version, commands, set_vll_dir, led_control, set_backlight, set_logging, get_lcd_info, set_bus_arbiter_mode, cache_flush, otp_dump, codec_enabled, measure_clock, measure_volts, measure_temp, get_config, hdmi_ntsc_freqs, render_bar, disk_notify, inuse_notify, sus_suspend, sus_status, sus_is_enabled, sus_stop_test_thread, egl_platform_switch, mem_validate, mem_oom, mem_reloc_stats, file,
vctest_memmap, vctest_start, vctest_stop, vctest_set, vctest_get, get_camera, get_mem and hdmi_status_show
```

## Check frequency of components

The `measure_clock <option>` command can check the frequency of several components of the Raspberry Pi: arm, core, h264, isp, v3d, uart, pwm, emmc, pixel, vec, hdmi, dpi. For instance:

```
# for src in arm core h264 isp v3d uart pwm emmc pixel vec hdmi dpi ; do \
     echo -e "$src:\t$(vcgencmd measure_clock $src)" ; \
done
arm:    frequency(45)=700000000
core:   frequency(1)=250000000
h264:   frequency(28)=0
isp:    frequency(42)=250000000
v3d:    frequency(43)=250000000
uart:   frequency(22)=3000000
pwm:    frequency(25)=0
emmc:   frequency(47)=100000000
pixel:  frequency(29)=154000000
vec:    frequency(10)=0
hdmi:   frequency(9)=163682000
dpi:    frequency(4)=0
```

## Check voltage of components

The command `measure_volts <option>` can check the voltage of core and RAM modules.

```
# for id in core sdram_c sdram_i sdram_p ; do \
     echo -e "$id:\t$(vcgencmd measure_volts $id)" ; \
done
core:   volt=1.20V
sdram_c:        volt=1.20V
sdram_i:        volt=1.20V
sdram_p:        volt=1.23V
```

## Check temperature

The command `measure_temp`` can check the temperature of the core.

```
# vcgencmd measure_temp
temp=42.8'C
```

## Check verified video codecs

The command `codec_enabled <option>` can check if a coded is enabled (H264, MPG2, WVC1, MPG4, MJPG, VP6, VP8, WMV9). Some of those codecs, such as MPG2 and VC1, requires special licensing, and VP6 and VP8 requires special firmware (https://www.raspberrypi.org/forums/viewtopic.php?p=269992#p269992). 

```
root@raspberrypi:~# \
for codec in H264 MPG2 WVC1 MPG4 MJPG WMV9 ; do \
    echo -e "$codec:\t$(vcgencmd codec_enabled $codec)" ; \
done
H264:   H264=enabled
MPG2:   MPG2=enabled
WVC1:   WVC1=enabled
MPG4:   MPG4=enabled
MJPG:   MJPG=enabled
WMV9:   WMV9=enabled
```

## Check configuration values

The command `get_config [config <parameter>|int|str]` Will print the values of configurable core options. The option `config` will show the value of specific configuration parameter you have set. The option `int` will show all configuration parameters which values are integer. Similarly, the option `str` will show all configuration parameters which values are strings. The full set of available configuration parameters are available at [[config.txt]].

## Show firmware version

The command `version` shows the current [[Raspberry Pi firmware|firmware]] version.

```
# vcgencmd version
Jan 13 2013 16:24:29
Copyright (c) 2012 Broadcom
version 362371 (release)
```

## Control output display

The command `display_power [0|1]` sets (disable/enable) the video output (thus saving a bit of power).


## References
* https://elinux.org/RPI_vcgencmd_usage