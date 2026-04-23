## ThinkPad T440p/T450s
### Stock BIOS
#### Keyboard Backlight
Can be turned off/on (1-2) via ACPI/sysfs, get/set/clear BIT(6)/BIT(7) with `ectool -w 0x0d -z ...` works.

* sysfs: `/sys/class/leds/tpacpi::kbd_backlight/brightness`
* acpi_call:
  * `\_SB.PCI0.LPC.EC.HKEY.MLCS 0`: Turns backlight off.
  * `\_SB.PCI0.LPC.EC.HKEY.MLCS 1`: Turns backlight on (low).
  * `\_SB.PCI0.LPC.EC.HKEY.MLCS 2`: Turns backlight on (high).
  * `\_SB.PCI0.LPC.EC.HKEY.MLCG`: Correct value (bits) returned...
    * `0x00` = Backlight off
    * `0x01` = Backlight on (low)
    * `0x02` = Backlight on (high)

## ThinkPad X230
Either ThinkLight or Backlight, you can't use both at the same time! One disables the other, even when controlled directly via `ectool`.

### Stock BIOS
#### Keyboard Backlight
Can be turned off/on (1-2) via ACPI/sysfs, get/set/clear BIT(6)/BIT(7) with `ectool -w 0x0d -z ...` works.

* sysfs: `/sys/class/leds/tpacpi::kbd_backlight/brightness`
* acpi_call:
  * `\_SB.PCI0.LPC.EC.HKEY.MLCS 0`: Turns backlight off.
  * `\_SB.PCI0.LPC.EC.HKEY.MLCS 1`: Turns backlight on (low).
  * `\_SB.PCI0.LPC.EC.HKEY.MLCS 2`: Turns backlight on (high).
  * `\_SB.PCI0.LPC.EC.HKEY.MLCG`: Correct value (bits) returned...
    * `0x00` = Backlight off
    * `0x01` = Backlight on (low)
    * `0x02` = Backlight on (high)
    * `0x10` = ThinkLight (!) on

#### ThinkLight
Can be turned off via ACPI/sysfs, but **not** turned on?! However, correct status reported by all interfaces.

* sysfs: `/sys/class/leds/tpacpi::thinklight/brightness`
* acpi_call:
  * `\_SB.PCI0.LPC.EC.KBLT`: Correct value returned. (`0x00`/`0x01`)
  * `\UCMS 13` (0x0d): Turns ThinkLight off!
  * `\UCMS 12` (0x0c): Nothing happens...

But get/set/clear BIT(1) with `ectool -w 0x3b -z ...` works. **Not an EC bug, looks like ACPI/SMM bug?**
