> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

## Coreboot
### Bits (as of 2026-05-07)
* Bit 3 @ `0x00`: *sticky_fn*
* Bit 3 @ `0x3b`: *f1_to_f12_as_primary* (**!**)
* Bit 4 @ `0xce`: *fn_ctrl_swap*

### New Bit Logic (WIP)
* Bit 3 @ `0x00`: unchanged (*sticky_fn*)
* Bit 4 @ `0x03`: **Sticky FN Lock LED?**
* Bit 2-3 @ `0x09`: **real *f1_to_f12_as_primary* toggle**
* Bit 3 @ `0x3b`: **not used anymore** (reserved for Fn+Esc action)
* Bit 4 @ `0xce`: unchanged (*fn_ctrl_swap*)

## Stock BIOS
| Stock BIOS settings <br /> <sub>(verified with T440p/T450s)</sub> | <sub>Bit 3 @</sub> <br /> `0x00` | <sub>Bit 4 @</sub> <br /> `0x03` | <sub>Bits @</sub> <br /> `0x09` | <sub>Bit 3 @ `0x3b`</sub> <br /> <sub>(1) default value <br /> (2) after Fn+Esc <br /> &nbsp;</sub> | FnLk LED state <br /> <sub>(1) default state <br /> (2) after Fn+Esc <br /> (3) Fn keypress</sub></sub> | Notes |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `sticky_fn=0` <br /> `f1_to_f12_as_primary=0` | 0 | 0 | `0x08` | 0 / **1** | off / **on** / `-` | <sub>LED is off if hotkeys are active. <br /> LED is on if F1-F12 are active. <br /> Not affected by Fn keypress.</sub>
| `sticky_fn=0` <br /> `f1_to_f12_as_primary=1` | 0 | 0 | `0x04` | 0 / **1** | off / **on** / `-` | <sub>LED is on if hotkeys are active. <br /> LED is off if F1-F12 are active. <br /> Not affected by Fn keypress.</sub>
| `sticky_fn=1` <br /> `f1_to_f12_as_primary=0` | **1** | **1** | `0x08` | 0 / `-` | off / `-` / **on** | <sub>LED is always off by default. <br /> LED is on while Fn key is active. <br /> Fn+Esc is ignored!</sub>
| `sticky_fn=1` <br /> `f1_to_f12_as_primary=1` | **1** | **1** | `0x04` | 0 / `-` | off / `-` / **on** | <sub>LED is always off by default. <br /> LED is on while Fn key is active. <br /> Fn+Esc is ignored!</sub>

# Old content (outdated!)
## T440p
Tested with Stock BIOS and coreboot.

* Bits 0-1 in EC RAM address `0x0e`
  - `0x0`: FN key not pressed
  - `0x1`: FN key pressed (waiting for another key)
  - `0x2`: FN key sticky (pressed twice)

### Stock BIOS only
* FN+Esc doesn't toggle FnLk when "sticky" option is enabled?! (But manual EC write works...)

## T450s
…

## Misc
* EC RAM address `0x00`:
  - Bit 3 (`0x08`): FN sticky
* EC RAM address `0x03`: (H8 `config3`)
  - Bit 4 (`0x10`):
    + `0x00`: Gets disabled by stock BIOS if "sticky" option is off. (FN LED represents Fn lock state)
      * with `sticky_fn=0`:
        - `f1_to_f12_as_primary=1`: FN LED is on if FnLk is active. (F1-F12 hotkeys)
        - `f1_to_f12_as_primary=0`:  FN LED is on if FnLk is active. (F1-F12 primary)
        - FN LED is off if FnLk is inactive.
      * with `sticky_fn=1`:
        - `f1_to_f12_as_primary=0`: FN LED is on if FnLk is inactive. (F1-F12 primary)
        - `f1_to_f12_as_primary=1`:  FN LED is on if FnLk is inactive. (F1-F12 hotkeys)
        - FN LED is off if FnLk is active.
    + `0x10`: Gets enabled by stock BIOS if "sticky" option is on. (FN LED represents Fn sticky key state)
      * with `sticky_fn=0`:
        - FN LED is only on while Fn key is pressed.
      * with `sticky_fn=1`:
        - FN LED is on if Fn key was pressed without another key. (EC waits for next scancode.)
* EC RAM address `0x09`:
  - Bit 3 (`0x08`): [Invert FnLk?](https://review.coreboot.org/c/coreboot/+/51179)
* EC RAM address `0x3b`:
  - Bit 3 (`0x08`): F1-F12 as primary
* EC RAM address `0xce`:
  - Bit 4 (`0x10`): FN/Ctrl swap
