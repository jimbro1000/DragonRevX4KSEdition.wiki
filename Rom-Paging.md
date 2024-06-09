# ROM Paging

The ROM on the main board provides 512KB, this can be mapped into the memory paging or associated with the regular ROM addresses.

The mechanism for ROM paging has not been defined. Until the paging mechanism is defined the lowest 16KB of the ROM is mapped to $8000 in the standard RAM/ROM memory scheme.

## ROM Programming

The ROM can be written in 256 byte blocks, this can be performed live, in-system. The limitation on this is that the ROM cannot be utilised for a read while the 256 block is being written. To prevent read operations the CPU needs to be paused and interrupts masked off, the copy from RAM to ROM must then be performed by the SAM.