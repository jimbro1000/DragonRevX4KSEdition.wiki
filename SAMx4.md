# Super SAMx4

The replacement for the original 6883 SAM is a synthetic FPGA solution (the Super SAMx4) that provides all of the original functionality required to operate the main board while adding new features to support the additional hardware.

## Memory

The expansion of the memory address space from 64KB to 16MB requires paging of the RAM, allowing software to associate blocks of the default addressable 64KB to any equivalent sized block within the full memory space.

## CPU Speed

The original Dragon CPU ran at 0.89MHz with options to run at higher speed depending on the address being accessed (address dependent mode) or full double speed but this rendered the video output unusable. The Super SAMx4 enables faster speed operations, the default remains 0.89MHz, address dependent mode is as before but the double speed does not disrupt the video output. In addition to this the CPU can run at 3.6MHz provided the fitted CPU can support it, for this it is recommended to use an Hitachi HD63C09e.

## Video Operation

In the original SAM, responsibility for video data reads is shared between the VDG and SAM. The SAM generates the video clock, the VDG generates the lowest single bit of the video address while the SAM expands the video address and triggers the data read. The speed of data reads is limited to 0.89MHz which equates to 1 bit of data per pixel of the video generation. With the CPU clock running at higher speeds the possibility for higher definition video is possible. With a stock VDG only the original video and pixel clock speeds are viable but an upgraded VDG can leverage more colours or higher resolution.

The standard SAM can repeat rows of video data for lower resolution modes or text modes but is limited to 12 rows (for text), 3 or 2 rows for graphic data. The SAMx4 extends the options to 8 rows (intended for text).

Another limitation of the standard SAM is that (unless set to DMA) the lower bits of the video address register are reset at the end of each row. This results in the address covering 16 bytes or 32 bytes of data are erased, the upgraded video can render 40 byte wide or 64 byte wide data which requires the standard reset of address bits needs to be modified.

note: the faster video operation results in an increase in the amount of RAM required for the video bitmap up to a maximum of 25KB

## SAMx4 Register Switches

For a comprehensive list of all SAM registers and their mapped addresses: [SAMx4 Registers](SAMx4-Registers)