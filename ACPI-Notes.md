## X230
### Stock BIOS
#### Keyboard Backlight
Can be turned off/on (1-2) via ACPI/sysfs, get/set/clear BIT(6)/BIT(7) with `ectool -w 0x0d -z ...` works.

* sysfs: `/sys/class/leds/tpacpi::kbd_backlight/brightness`
* acpi_call:
  * ?

#### ThinkLight
Can be turned off via ACPI/sysfs, but **not** turned on?! However, correct status reported by all interfaces.

* sysfs: `/sys/class/leds/tpacpi::thinklight/brightness`
* acpi_call:
  * `\_SB.PCI0.LPC.EC.KBLT`: Correct value returned.
  * `\UCMS 13` (0x0d): Turns ThinkLight off!
  * `\UCMS 12` (0x0c): Nothing happens...

But get/set/clear BIT(1) with `ectool -w 0x3b -z ...` works. Not an EC bug, looks like ACPI/SMM bug?
