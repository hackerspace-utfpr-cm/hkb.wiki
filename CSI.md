CSI or Camera Serial Interface. It is an implementation of the MIPI Alliance standard, more precisely the MIPI CSI-2. The hardware interface has 15 pins, supporting up to four data lanes, where each lane has a maximum of 1 Gbps bandwidth, to provide a total bandwidth of 4 Gbps. Cameras connected to this interface are expected to implement support MIPI Camera Command Set (MIPI CCS).

In the Raspberry Pi, the CSI connector consists of a surface mount ZIF 15 socket. It can be considered as two smaller interfaces (not all channels 15 are used). The first interface is for the transfer of data and clock signals from the camera to the processor in one direction only. This physical layer, also know as D-PHY2, has a signaling scheme known as Low Voltage Differential Signalling (SubLVDS), allowing data rates of up to 800 Mbps per lane with 1 Gbps set as a practical limit.  There are two lanes available for the Raspberry Pi..

The second interface consists of SCL/SDA  lines, which is a bidirectional control link.

are very detailed and describe the physical layer known as  In practice, the data rate can vary a lot and depends upon the quality of the interconnections.
This is a high-speed data communication bus and noise is of huge concern to the design engineer. Although this type of serial communication generates negligible crosstalk, the specification suggests using minimum clock rates for the camera module. The CSI transmission clock is source synchronous and the main processor may produce it instead to avoid noise interference on the camera module. The data transmission supports a wide range of data types such as RGB, RAW, YUV, generic, or byte based programmer defined.


For a 1 Gb bandwidth, the specification defines six pins consisting of two for data, two for control, and two for clock. For 2 Gb bandwidth, eight pins consisting of four for data (two lanes), two for control, and two for clock are required. There is also an additional pair of data lines for serial communication to set the bridge registers.

The great thing about the CSI-2 communication standard is that it uses a minimum number of physical pins. To figure out which are the data, clock, and control pins on the Raspberry Pi connector I just did a bit of reverse engineering probing with an oscilloscope. 




## References
* https://mipi.org/specifications/camera-and-imaging
* https://mipi.org/specifications/csi-2
* https://mipi.org/specifications/camera-command-set
# https://www.petervis.com/Raspberry_PI/Raspberry_Pi_CSI/Raspberry_Pi_CSI_Camera_Interface.html