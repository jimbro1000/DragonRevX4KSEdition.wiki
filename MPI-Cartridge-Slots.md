# Cartridge Slots

Instead of the standard single cartridge slot the board has an integral MPI with four slots. These (should) behave the same as the standard CoCo MPI slots.

A default slot needs to be selected using the two dip switches.

## CPU Performance

While reading from the R2 ROM address space the CPU can only operate at the normal 1x clock speed due to the time required to read from original cartridge ROMs. If higher performance is needed the ROM image should be shadow copied into RAM and appropriate paging allocated.

## ToDo

An option to disable the MPI support so that the board behaves as a standard (single) cartridge port

## GAL programming

The programming for the GAL that provides MPI logic is borrowed from an existing project. The source for the GAL can be found on the [CoCoDragonMultipak Repo](https://github.com/TheLittleEngineers/CoCoDragon-MultiPakInterface-CC-Multi-Pak_Version_1.2)