The main processor of Raspberry PI includes a GPU created by Broadcom, model VideoCore IV. 

One of the configurations supported regarding the GPU is the memory shared between CPU and GPU. Usually you want most memory available to the CPU, but several multimedia applications (and firmware) requires GPU processing power and, thus, memory. The control of the amount of memory shared between them is set by the parameter `gpu_mem` at [[config.txt]].

The `gpu_mem` parameter is set in megabytes (MiB).  The default value is 64. Although the default is set to 64 MiB, a value of 160 MiB works better for most workloads. The minimum value is 16. The maximum depends of the amount of RAM installed in the board: it is usually 64 MiB less than the current installed RAM: 192 (for 256 MiB), 448 (for 512 MB) and 944 (for 1024 MB).

If you are using a single disk image for different Raspberry Pi models, you can set the parameters `gpu_mem_256`, `gpu_mem_512` and `gpu_mem_1024`. Each of those parameters is used to the corresponding amount of installed RAM. Once set and active any of these parameters, the `gpu_mem` parameter is ignored.

## References
* https://www.raspberrypi.org/documentation/configuration/config-txt/memory.md