> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

## T440p (with Coreboot)
* Bits 0-1 in EC RAM address `0x0e`
  - `0x0`: FN key not pressed
  - `0x1`: FN key pressed (waiting for another key)
  - `0x2`: FN key sticky (pressed twice)

## Misc
* Bit 4 (**not** 3!) in EC RAM address `0x03`: [Invert FN LED?](https://review.coreboot.org/c/coreboot/+/51179) (obviously set in stock BIOS; missing in coreboot at H8 `config3`)
