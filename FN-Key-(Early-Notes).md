> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

## T440p
Tested with Stock BIOS and coreboot.

* Bits 0-1 in EC RAM address `0x0e`
  - `0x0`: FN key not pressed
  - `0x1`: FN key pressed (waiting for another key)
  - `0x2`: FN key sticky (pressed twice)

### Stock BIOS only
* FN+Esc doesn't toggle FnLk when "sticky" option is enabled?! (But manual EC write works...)

## Misc
* EC RAM address `0x00`:
  - Bit 3 (`0x08`): FN sticky
* EC RAM address `0x03`:
  - Bit 4 (`0x10`): [Invert FN LED?](https://review.coreboot.org/c/coreboot/+/51179) (H8 `config3`)
    + `0x00`: Gets disabled by stock BIOS if "sticky" option is off. (FN LED represents Fn lock state)
    + `0x10`: Gets enabled by stock BIOS if "sticky" option is on. (FN LED represents Fn sticky state; LED is on while Fn is pressed once/twice and EC waits for next key)
* EC RAM address `0x3b`:
  - Bit 3 (`0x08`): F1-F12 as primary
* EC RAM address `0xce`:
  - Bit 4 (`0x10`): FN/Ctrl swap
