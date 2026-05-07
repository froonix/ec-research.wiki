> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

## T440p (with Coreboot)
* Bits 0-1 in EC RAM address `0x0e`
  - `0x0`: FN key not pressed
  - `0x1`: FN key pressed (waiting for another key)
  - `0x2`: FN key sticky (pressed twice)

## Misc
* EC RAM address `0x00`:
  - Bit 3 (`0x08`): FN sticky
* EC RAM address `0x01`:
  - Bit 3 (`0x08`): UNKNOWN (but related to "Invert FN LED"?)
* EC RAM address `0x03`:
  - Bit 4 (`0x10`): [Invert FN LED?](https://review.coreboot.org/c/coreboot/+/51179) (obviously set in stock BIOS; missing in coreboot at H8 `config3`)
* EC RAM address `0x3b`:
  - Bit 3 (`0x08`): F1-F12 as primary
* EC RAM address `0xce`:
  - Bit 4 (`0x10`): FN/Ctrl swap
