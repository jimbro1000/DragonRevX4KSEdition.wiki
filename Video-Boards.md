# Video Expansion Slot

The main board dedicates the first (top) expansion slot to video. Default composite output is via a compact 3.5mm jack on the main board (with stereo audio) but the video can also be supplemented with additional output formats via the edge of the expansion slot. Any video output using this option will not provide audio.

## PAL and NTSC

The standard video output options are the original PAL and NTSC formats. These can either be Rev3 video boards on a carrier to fit the expansion slot or a dedicated video board. Both the PAL and NTSC boards are designed to replicate the original video output formats for the Dragon and Tank Dragon. In both cases output is only via the standard 3.5mm video port.

The NTSC board is the simplest option to build with just some basic through-hold components. The PAL board is substantially more complex, different versions have been developed in the search for the best video output quality. The PAL circuit requires a significant number of logic ICs and can be built using either through-hole components or surface mount components.

The PAL board is the only video option that requires -5V

## PAL RGB

One of the video boards in development removes the need for the LM1889 modulator by converting the YPrPb format output from the 6847 directly into RGB, this can be consumed either as RGB or as composite through the regular video jack. The board is switchable between NTSC and PAL

## DragonPlus Electronics SuperRGB

A simplified version of the PAL video board can be prepared, providing a high quality sampled RGB. This does not drive the regular composite output

## Super 6847x4

A complete replacement for the 6847 is in development, this provides additional video modes and features that are simply not possible with the original 6857. By default this is still compatible with the original video modes but can operate as PAL or NTSC

## Alternative Video Support

The video expansion slot can theoretically be used to provide completely different video systems. The slot has access to the data bus on both the SAM issued data reads or directly from the CPU, but not the address bus. The board could have its own memory and programmable through the data port. If the video system needs access to the address bus it needs to be fitted to the third or fourth expansion slots

The SAM can be modified to suspend video reads allowing the memory reads to be issued from the expansion board, or to use shared memory on the board