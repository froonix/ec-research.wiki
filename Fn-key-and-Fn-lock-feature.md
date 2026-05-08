> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

* Motivation: Impact on FnLk LED?
* Results: Oh boy, that's a gold mine!

## Stock BIOS
| Stock BIOS settings <br /> <sub>(verified with T440p/T450s)</sub> | <sub>Bit 3 @</sub> <br /> `0x00` | <sub>Bit 4 @</sub> <br /> `0x03` | <sub>Bits @</sub> <br /> `0x09` | <sub>Bit 3 @ `0x3b`</sub> <br /> <sub>(1) default value <br /> (2) after Fn+Esc <br /> &nbsp;</sub> | FnLk LED state <br /> <sub>(1) default state <br /> (2) after Fn+Esc <br /> (3) Fn keypress</sub></sub> | Notes |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `sticky_fn=0` <br /> `f1_to_f12_as_primary=0` | 0 | 0 | `0x08` | 0 / **1** | off / **on** / `-` | <sub>LED is off if hotkeys are active. <br /> LED is on if F1-F12 are active. <br /> Not affected by Fn keypress.</sub>
| `sticky_fn=0` <br /> `f1_to_f12_as_primary=1` | 0 | 0 | `0x04` | 0 / **1** | off / **on** / `-` | <sub>LED is on if hotkeys are active. <br /> LED is off if F1-F12 are active. <br /> Not affected by Fn keypress.</sub>
| `sticky_fn=1` <br /> `f1_to_f12_as_primary=0` | **1** | **1** | `0x08` | 0 / `-` | off / `-` / **on** | <sub>LED is always off by default. <br /> LED is on while Fn key is active. <br /> Fn+Esc is ignored!</sub>
| `sticky_fn=1` <br /> `f1_to_f12_as_primary=1` | **1** | **1** | `0x04` | 0 / `-` | off / `-` / **on** | <sub>LED is always off by default. <br /> LED is on while Fn key is active. <br /> Fn+Esc is ignored!</sub>

### Test: EC Writes
| Test Case <br /> <sub>(verified with T440p)</sub> | <sub>Bit 3 @</sub> <br /> `0x00` | <sub>Bit 4 @</sub> <br /> `0x03` | <sub>Bits @</sub> <br /> `0x09` | <sub>Bit 3 @</sub> <br /> `0x3b` | <sub>Sticky <br /> Fn Key</sub> | <sub>FnLk <br /> LED</sub> | <sub>F1-F12 <br /> mapping</sub> | Notes |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| -               |   0   |   0   | `0x08` |   0   |   off  |   off  |   hotkeys   |
| `0x04` > `0x09` |   0   |   0   | `0x04` |   0   |   off  |   off  | **primary** | switched like BIOS   |
| after Fn+Esc    |   0   |   0   | `0x04` | **1** |   off  | **on** |   hotkeys   | switched with Fn+Esc |

### Sticky Fn
Bits 0-1 in `0x0e` are obviously reserved for sticky FN operation!

  - `0x0`: Fn key not pressed
  - `0x1`: Fn key pressed (waiting for another scancode)
  - `0x2`: Fn key sticky (pressed twice; waiting until pressed again)

## Coreboot
### Bits (as of 2026-05-07)
* Bit 3 @ `0x00`: *sticky_fn*
* Bit 3 @ `0x3b`: *f1_to_f12_as_primary* (**!**)
* Bit 4 @ `0xce`: *fn_ctrl_swap*

### New Bit Logic (WIP)
* Bit 3 @ `0x00` (part of `config0`): unchanged (*sticky_fn*)
* Bit 4 @ `0x03` (part of `config3`): **Sticky FN Lock LED?**
* Bit 2-3 @ `0x09`: **real *f1_to_f12_as_primary* toggle**
* Bit 3 @ `0x3b`: **not used anymore** (reserved for Fn+Esc action)
* Bit 4 @ `0xce`: unchanged (*fn_ctrl_swap*)
