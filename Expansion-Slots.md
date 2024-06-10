# Expansion Slot Specification

The expansion slots utilise a format similar to the IBM ISA expansion slots.

| Usage | A pin | B pin | Usage |
| ----- | ----- | ----- | ----- |
| Video (slot 1)/NC | A1 | B1 | Ground |
| D7 | A2 | B2 | RESET |
| D6 | A3 | B3 | +5V |
| D5 | A4 | B4 | HALT |
| D4 | A5 | B5 | -5V (slot 1)/NC |
| D3 | A6 | B6 | NHS (slot 1)/SZ0 |
| D2 | A7 | B7 | +3.3V |
| D1 | A8 | B8 | FS (slot 1)/SZ1 |
| D0 | A9 | B9 | +12V |
| SLOTSELECT | A10 | B10 | GND |
| DA0 (slot 1)/AUDIO_D(slot 2)/NC | A11 | B11 | R/W |
| CSS (slot 1)/AUDIO_E(slot 2)/NC | A12 | B12 | DO7 (slot 1)/GND |
| A/G (slot 1)/AUDIO_F(slot 2)/NC | A13 | B13 | DO6 (slot 1)/+3.3V |
| RAS0 | A14 | B14 | DO5 (slot 1)/Z21 |
| Z0 | A15 | B15 | DO4 (slot 1)/Z20 |
| Z1 | A16 | B16 | DO3 (slot 1)/Z19 |
| Z2 | A17 | B17 | DO2 (slot 1)/Z18 |
| Z3 | A18 | B18 | DO1 (slot 1)/Z17 |
| Z4 | A19 | B19 | DO0 (slot 1)/Q |
| Z5 | A20 | B20 | E |
| Z6 | A21 | B21 | NC (slot 1)/P1x |
| Z7 | A22 | B22 | P1x+1 |
| Z8 | A23 | B23 | FIRQ |
| Z9 | A24 | B24 | IRQ |
| Z10 | A25 | B25 | NMI |
| Z11 | A26 | B26 | GM2(slot 1)/AUDIO_A(slot 2)/NC |
| Z12 | A27 | B27 | GM1(slot 1)/AUDIO_B(slot 2)/NC |
| Z13 | A28 | B28 | GM0(slot 1)/AUDIO_C(slot 2)/NC |
| Z14 | A29 | B29 | +5V |
| Z15 | A30 | B30 | VCLK |
| Z16 | A31 | B31 | GND |

## Slot Usage

### Video Slot - Slot 1

Slot 1 is dedicated to video generation, with a composite video feed to the main board that is only available over this slot. No dedicated memory is supported, instead the board shares the memory on the main board. A single PIA port (B on PIA 1) is available.

### Audio Slot - Slot 2

Slot 2 is semi-dedicated to audio generation, providing two audio channels to the main board that are not available on the other expansion slots. Two PIA ports (C and D) are provided but are expected to be used by the two sound generators. The memory base address is $400000.

### Slot 3

Expansion slot 3 has two PIA port address blocks (E and F under PIA 1) and a memory base address of $80000.

### Slot 4

Expansion slot 4 is only available on larger ATX format main boards. The fourth slot is functionally the same as slot 3 except for the two PIA ports and memory base address. PIA ports (G and H) are available and a memory base address of $C00000.

## Memory Capacity

The SZ0 and SZ1 pins are used to define how much memory is onboard an expansion card.

| SZ0 | SZ1 | Memory |
| --- | --- | ------ |
|  0  |  0  | 0MB    |
|  0  |  1  | 1MB    |
|  1  |  0  | 2MB    |
|  1  |  1  | 4MB    |
