### Protocol

**Design**

The basic layout of the LED dance floor would be 3 by 3 tile dance floor each with 9 LEDs in a 3 by 3 matrix per tile. In the center tile would be a microcontroller that would control the LED Array color. The first controller block would receive a 27-bit signal with 3 bits dedicated to the color, x, and y coordinate of each tile from the FPGA. This signal would then be propagated along by shift registers on each control block that would hold the signal in their memory until a new signal is sent by the FPGA. Each controller block would be connected by twisted pair wiring to help with signal integrity. There will be a total of 10 wired connections, the first between the FPGA and the starting block and then to 8 connections between the control blocks as shown in the diagram. The final connection will be between the final control block and the first control block to tell the shift register to send the new color code from the FPGA down the pipeline.


![](https://github.com/RossC3/BUS/blob/master/20190428_232745.jpg)

**Timing**

For estimating the timing shown in the parts list, the estimations were based on things like clock speed for the FPGA and Microcontroller, shift delays for the register, and loss over distance in the wiring. For the microcontroller the base clock of 20 MHz was multiplied by the number of microcontrollers (9) and by the number of signals sent by the number of signals between every controller that needed to be sent to the shift register on each block (18- 9 for each 27 bit signal and 9 for the shift signal to the microcontroller). A similar process was used to determine the timing in seconds for the FPGA component. For the wiring, it was assumed based on data sheets that there was propagation delay every foot of wire with our assumed total wire length to be about 14 feet between all tiles and the FPGA. Finally, for the shift registers, it was calculated based on data sheets what the average shift speed was for one to send the data down the pipeline based on a frequency of 260 MHz. These were all added and converted to seconds. In retrospect, this number does seem rather small.

### Costs

![](https://github.com/RossC3/BUS/blob/master/Chart.PNG)
