CSI or Camera Serial Interface. It is an implementation of the MIPI Alliance standard, more precisely the MIPI CSI-2. The hardware interface has 15 pins, supporting up to four data lanes, where each lane has a maximum of 1 Gbps bandwidth, to provide a total bandwidth of 4 Gbps. Cameras connected to this interface are expected to implement support MIPI Camera Command Set (MIPI CCS).

In the Raspberry Pi, the CSI connector consists of two smaller interfaces. The first interface is for the transfer of data and clock signals from the camera to the processor in one direction only. The second interface consists of SCL/SDA lines, which is a bidirectional control link.

## References
* https://mipi.org/specifications/camera-and-imaging
* https://mipi.org/specifications/csi-2
* https://mipi.org/specifications/camera-command-set
# https://www.petervis.com/Raspberry_PI/Raspberry_Pi_CSI/Raspberry_Pi_CSI_Camera_Interface.html