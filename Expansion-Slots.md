# Expansion Slot Specification

The expansion slots utilise a format similar to the IBM ISA expansion slots.

| Usage | A pin | B pin | Usage |
| ----- | ----- | ----- | ----- |
| Video (slot 1 only)/NC | 1 | 1 | Ground |

## Video Slot - Slot 1

Slot 1 is dedicated to video generation, with a composite video feed to the main board that is only available over this slot. No dedicated memory is supported, instead the board shares the memory on the main board. A single PIA port (B on PIA 1) is available.

## Audio Slot - Slot 2

Slot 2 is semi-dedicated to audio generation, providing two audio channels to the main board that are not available on the other expansion slots. Two PIA ports (C and D) are provided but are expected to be used by the two sound generators. The memory base address is $400000.

## Slot 3

Expansion slot 3 has two PIA port address blocks (E and F under PIA 1) and a memory base address of $80000.

## Slot 4

Expansion slot 4 is only available on larger ATX format main boards. The fourth slot is functionally the same as slot 3 except for the two PIA ports and memory base address. PIA ports (G and H) are available and a memory base address of $C00000.