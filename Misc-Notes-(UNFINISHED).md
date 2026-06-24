> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

* 0x32: Wake-up event config? (LID, ...)
* Bit 4 (`0x10`) @ address `0x3b`: USB power on/off
* Bit 3 (`0x08`) @ address `0x01`: ?
* Address `0x78`: ?

## TODO
Research various battery fields from tp_smapi:

* <s>power_avg</s>/current_avg: 0xa6 @ 0x01/0x11?
* temperature: 0xa8 @ 0x02/0x12? (deci-Kelvin?)
* first_use_date: 0xa4 @ 0x02/0x12? (16bit)
* manufacture_date: 0xa8 @ 0x02/0x12? (16bit)
* barcoding: page 0x07/0x17
* group?_voltage: n/a
* ...

### Decode Data
`$v = Little Endian ("00 11" from a dump is 0x1100 in this example)`

#### Date
Credits: [show_tp_ec_bat_date() @ tp_smapi.c](https://github.com/linux-thinkpad/tp_smapi/blob/master/tp_smapi.c)

```bash
php -r '$v = 0x4498; printf("%04d-%02d-%02d\n", ($v >> 9) + 1980, ($v >> 5) & 0xF, $v & 0x1F);'
```

#### Temperature (°C)
Credits: [show_battery_temperature() @ tp_smapi.c](https://github.com/linux-thinkpad/tp_smapi/blob/master/tp_smapi.c)

```bash
php -r '$v = 0x0bf0 * 10; printf("%f\n", ($v - -273.15) / 1000);'
```

