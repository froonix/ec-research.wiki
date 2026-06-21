> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

| Function                                                | EC RAM <br /> (BAT0) | EC RAM <br /> (BAT1) | Value           | Human Readable   |
| :-----------------------------------------------------: | :------------------: | :------------------: | :-------------: | :--------------: |
| Start **Force Discharge** <br /> (Linux ACPI Style)     | `0xb4`               | `0xb5`               | `0x06`          | BIT(1) \| BIT(2) |
| <s>Start **Force Discharge** <br /> (RAW/EC Style) </s> |  <s>`0xb4` </s>      |  <s>`0xb5`</s>       |  <s>`0x04` </s> |  <s>BIT(2) </s>  |
| Stop **Force Discharge** <br /> (Auto Charge?)          | `0xb4`               | `0xb5`               | `0x03`          | BIT(0) \| BIT(1) |
| Start **Inhibit Charge**                                | `0xb4`               | `0xb5`               | `0x02`          | BIT(1)           |
| Stop **Inhibit Charge** <br /> (Auto Charge?)           | `0xb4`               | `0xb5`               | `0x01`          | BIT(0)           |

(See comments in [CB:93200](https://review.coreboot.org/c/coreboot/+/93200) why `0x04` is a bad idea!)

| Battery | Status                     | EC RAM | Value  | Human Readable |
| :-----: | :------------------------: | :----- | :----: | :------------: |
| BAT0    | **Inhibit-Charge** active  | `0x0f` | `0x01` | BIT(0)         |
| BAT1    | **Inhibit-Charge** active  | `0x0f` | `0x02` | BIT(1)         |
| BAT0    | **Force-Discharge** active | `0x0f` | `0x04` | BIT(2)         |
| BAT1    | **Force-Discharge** active | `0x0f` | `0x08` | BIT(3)         |

Linux `sysfs` charge behaviour with `thinkpad_acpi`:
* `/sys/class/power_supply/BAT?/charge_behaviour`
  - `[auto] inhibit-charge force-discharge`

(With latest stock BIOS on all devices. Linux Kernel 6.1.x from Debian 12.)

## T450s
### Inhibit-Charge
* When enabled: Immediately affects both batteries (BAT0/BAT1) and status of both batteries will be changed.
* However, resetting it to `auto` leaves the other battery always in `inhibit-charge` behaviour!
* Sometimes it throws an I/O error? (Seen on BAT1 after fiddling around with BAT0.)
* Remains active after AC detach/attach! (tested on T440p / verify on T450s)

### Force-Discharge
* Individual control for each battery, separate status.
* Can be stopped by resetting the behaviour to `auto`.
* Stops if AC is detached! (tested on T440p / verify on T450s)
