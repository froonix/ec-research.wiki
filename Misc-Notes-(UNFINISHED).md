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

### Decode Date
```bash
# $v = Little Endian ("00 11" from a dump is 0x1100 in this example)
php -r 'var_dump($v = 0x1100, $v & 0x1F, ($v >> 5) & 0xF, ($v >> 9) + 1980);'
```

