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
| $FF00 - $FFEF | SAM registers |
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

