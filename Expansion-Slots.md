# Expansion Slot Specification

The expansion slots utilise a format similar to the IBM ISA expansion slots.

| Usage | A pin | B pin | Usage |
| ----- | ----- | ----- | ----- |
| Video (slot 1)/NC | A1 | B1 | Ground |
| D7 | A2 | B2 | !RESET |
| D6 | A3 | B3 | +5V |
| D5 | A4 | B4 | HALT |
| D4 | A5 | B5 | -5V (slot 1)/NC |
| D3 | A6 | B6 | !NHS (slot 1)/SZ0 |
| D2 | A7 | B7 | +3.3V |
| D1 | A8 | B8 | !FS (slot 1)/SZ1 |
| D0 | A9 | B9 | +12V |
| SLOTSELECT | A10 | B10 | GND |
| RAS0 | A11 | B11 | R/W |
| Z19 | A12 | B12 | ID0 |
| Z18 | A13 | B13 | ID1 |
| Z17 | A14 | B14 | ID2 |
| Z16 | A15 | B15 | NC |
| Z15 | A16 | B16 | DA0 (slot 1)/OUT_D (slot2)/NC |
| Z14 | A17 | B17 | CSS (slot 1)/OUT_E (slot2)/NC |
| Z13 | A18 | B18 | !A/G (slot 1)/OUT_F (slot2)/NC |
| Z12 | A19 | B19 | Q |
| Z11 | A20 | B20 | E |
| Z10 | A21 | B21 | NC (slot 1)/P1x |
| Z9 | A22 | B22 | P1x+1 |
| Z8 | A23 | B23 | HS (slot1)/!FIRQ |
| Z7 | A24 | B24 | VS (slot1)/!IRQ |
| Z6 | A25 | B25 | NC (slot1)/!NMI |
| Z5 | A26 | B26 | GM2(slot 1)/AUDIO_A(slot 2)/NC |
| Z4 | A27 | B27 | GM1(slot 1)/AUDIO_B(slot 2)/NC |
| Z3 | A28 | B28 | GM0(slot 1)/AUDIO_C(slot 2)/NC |
| Z2 | A29 | B29 | +5V |
| Z1 | A30 | B30 | VCLK |
| Z0 | A31 | B31 | GND |

## Slot Usage

### Video Slot - Slot 1

Slot 1 is dedicated to video generation, with a composite video feed to the main board that is only available over this slot. No dedicated memory is supported, instead the board shares the memory on the main board. A single PIA port (B on PIA 1) is available.

### Audio Slot - Slot 2

Slot 2 is semi-dedicated to audio generation, providing two audio channels to the main board that are not available on the other expansion slots. Two PIA ports (C and D) are provided but are expected to be used by the two sound generators. The memory base address is $80000.

### Slot 3

Expansion slot 3 has two PIA port address blocks (E and F under PIA 1) and a memory base address of $90000.

### Slot 4

Expansion slot 4 is only available on larger ATX format main boards. The fourth slot is functionally the same as slot 3 except for the two PIA ports and memory base address. PIA ports (G and H) are available and a memory base address of $A0000.

### Slot 5-8

Higher expansions slots are possible but are only available on a full ATX format board. These slots have a single PIA block allocated from P0c to P0f. (P0a is the onboard PIA1, P0b is the onboard UART). Memory base addresses are set at 1MB intervals from $B0000 upwards.

## Memory Capacity

The SZ0 and SZ1 pins are used to define how much memory is onboard an expansion card. By default the SZ0 and SZ1 are pulled down to low (0). All cards must set 1 or more bits high to indicate the card is present and the memory capacity.

| SZ0 | SZ1 | Memory      |
| --- | --- | ----------- |
|  0  |  0  | not present |
|  1  |  0  | 0KB         |
|  0  |  1  | 512KB       |
|  1  |  1  | 1MB         |

Expansion slot memory is used in preference to any memory on the main board in an overlapping address space. The final 512KB of memory in the 16MB address range is always the onboard ROM.

## Slot Identification

The slot has 3 pins allocated to identifying the slot back to the card.

| ID0 | ID1 | ID3 | Slot Number    |
| --- | --- | --- | -------------- |
|  0  |  0  |  0  | Slot 1 (video) |
|  1  |  0  |  0  | Slot 2 (audio) |
|  0  |  1  |  0  | Slot 3         |
|  1  |  1  |  0  | Slot 4         |
|  0  |  0  |  1  | Slot 5         |
|  1  |  0  |  1  | Slot 6         |
|  0  |  1  |  1  | Slot 7         |
|  1  |  1  |  1  | Slot 8         |
