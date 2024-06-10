# Memory Map

By default the RevX4 maintains the original Dragon memory mapping. The computer boots into a RAM/ROM mixed memory mode and should be compatible with regular software. The SAMx4 must be switched from compatibility mode to expanded mode in order to access the advanced features

## Map

| Address Range | Usage | Notes |
| ------------- | ----- | ----- |
| $0000 - $7FFF | Lower 32K RAM page | Can be remapped to the upper 32K using P1 under RAM/ROM memory map type |
| $8000 - $9FFF | Lower system ROM (R0) | The last 16 bytes are mapped to $FFF0 - $FFFF |
| $A000 - $BFFF | Upper system ROM (R1) | |
| $C000 - $FF00 | External ROM (R2) | |
| $C000 - $FF00 | Upper 32K RAM page | Under RAM only memory map type |
| $FF00 - $FFEF | SAM registers and Peripheral IO |
| $FF00 - $FF1F | PIA 0 & Serial port |
| $FF20 - $FF23 | PIA 1 |
| $FF24 - $FF27 | PIA 1b | video expansion slot |
| $FF28 - $FF2F | PIA 1c and 1d | audio expansion slot |
| $FF30 - $FF37 | PIA 1e and 1f | expansion slot 3 |
| $FF38 - $FF3F | PIA 1g and 1h | expansion slot 4 |
| $FF40 - $FF5F | PIA 2 | external |
| $FF60 - $FFBF | reserved |
| $FF90 | Set task id |
| $FFA0 | Select paging register | Registers are selected for the current task only |
| $FFA1 | Upper byte of page register |
| $FFA2 | Lower byte of page register | Writing to the lower byte commits changes to the selected register |
| $FFC0 - $FFDF | SAM | see [SAMx4 Registers](SAMx4-Registers) |
| $FFE0 - $FFEF | reserved |
| $FFF0 - $FFFF | CPU vectors |

### Expanded Memory Map

| Address Range | Notes |
| ------------- | ----- |
| $000000 - $00FFFF | CPU and VDG addressable range |
| $000000 - $01FFFF | VDG addressable range in expanded mode |
| $010000 - $3FFFFF | Maximum onboard paged RAM |
| $400000 - $7FFFFF | RAM bound to expansion slot 2 |
| $800000 - $BFFFFF | RAM bound to expansion slot 3 |
| $C00000 - $FFFFFF | RAM bound to expansion slot 4 (not on flex-atx board) |

