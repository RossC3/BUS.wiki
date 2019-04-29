### Protocol

**Design**

The basic layout of the LED dance floor would be 3 by 3 tile dance floor each with 9 LEDs in a 3 by 3 matrix per tile. In the center tile would be a microcontroller that would control the LED Array color. The first controller block would receive a 27-bit signal with 3 bits dedicated to the color, x, and y coordinate of each tile from the FPGA. This signal would then be propagated along by shift registers on each control block that would hold the signal in their memory until a new signal is sent by the FPGA. Each controller block would be connected by twisted pair wiring to help with signal integrity. There will be a total of 10 wired connections, the first between the FPGA and the starting block and then to 8 connections between the control blocks as shown in the diagram. The final connection will be between the final control block and the first control block to tell the shift register to send the new color code from the FPGA down the pipeline.


**Timing**


### Costs


