Linux `sysfs` charge behaviour with `thinkpad_acpi`:
* `/sys/class/power_supply/BAT?/charge_behaviour`
  - `[auto] inhibit-charge force-discharge`

(With latest stock BIOS on all devices. Linux Kernel 6.1.x from Debian 12.)

## T450s
### Inhibit-Charge
* When enabled: Immediately affects both batteries (BAT0/BAT1) and status of both batteries will be changed.
* However, resetting it to `auto` leaves the other battery always in `inhibit-charge` behaviour!
* Sometimes it throws an I/O error? (Seen on BAT1 after fiddling around with BAT0.)

### Force-Discharge
* Individual control for each battery, separate status.
* Can be stopped by resetting the behaviour to `auto`.
