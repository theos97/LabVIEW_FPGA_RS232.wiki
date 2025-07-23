Welcome to the LabVIEW_FPGA_RS232 wiki!

This is a LabVIEW FPGA bit banging RS-232 project. 
Bit Banging is a technique for controlling a general purpose input and/or output to simulate a serial bus.

Usually in engineering a UART is used for serial communications. But, a UART is not always convenient if you don't have the physical space to add an additional card or module to your system. Adding an additional chassis to your design to only accommodate a serial bus UART might be expensive and not needed if you have I/O physically capable of driving the required baud rate. 
Bit Banging allows the user to take advantage of any spare I/O that may be free and available in your design. 

***NOTE***
Considerations must be considered when deciding to use a spare I/O for Bit Banging.
1. **Sample Rate.** This software samples input at 8x the bit speed. If your hardware can not physically sample at 8x the bit speed then a slower baud rate will be needed. 
2. **Voltage Levels.**  RS-232 voltage levels tend to be a suggestion than a hard requirement in practical designs. Voltages can swing between -20 to +20 volts. With practical hands on experience usually seeing +/-7Volts.  There are several really cheap and solid line drivers available for the RS-232 protocol. The [MAX3232](https://www.ti.com/lit/ds/symlink/max3232.pdf) chip is a good example of a minimal design that can connect to +3.3Volt or +5V TTL logic. 
