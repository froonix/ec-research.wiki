> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

## T440p
Tested with Stock BIOS and coreboot.

* Bits 0-1 in EC RAM address `0x0e`
  - `0x0`: FN key not pressed
  - `0x1`: FN key pressed (waiting for another key)
  - `0x2`: FN key sticky (pressed twice)
* FN+Esc doesn't toggle FnLk when "sticky" option is enabled?! (But manual EC write works...)
* "Invert FN LED" doesn't exist as option in the stock BIOS but it's funktional.

## Misc
* EC RAM address `0x00`:
  - Bit 3 (`0x08`): FN sticky
* EC RAM address `0x03`:
  - Bit 4 (`0x10`): [Invert FN LED?](https://review.coreboot.org/c/coreboot/+/51179) (H8 `config3`)
    + `0x00`: Gets disabled if sticky option is off. (FN LED represents FnLk state)
    + `0x10`: Gets enabled if sticky option is on. (FN LED represents Fn key state)
* EC RAM address `0x3b`:
  - Bit 3 (`0x08`): F1-F12 as primary
* EC RAM address `0xce`:
  - Bit 4 (`0x10`): FN/Ctrl swap
