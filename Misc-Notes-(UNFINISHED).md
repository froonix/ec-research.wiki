> [!NOTE]
> This page is dedicated exclusively to ThinkPads!

* 0x32: Wake-up event config? (LID, ...)
* Bit 4 (`0x10`) @ address `0x3b`: USB power on/off
* Bit 3 (`0x08`) @ address `0x01`: ?
* Address `0x78`: ?

## TODO
Research various battery fields from tp_smapi:

* ✨ <s>power_avg</s>/current_avg: 0xa6 @ 0x01/0x11? (UNVERIFIED!)
* ✅ first_use_date: 0xa4 @ 0x02/0x12? (16bit)
* ✅ manufacture_date: 0xa8 @ 0x02/0x12? (16bit)
* ✅ barcoding: page 0x07/0x17
* ❌ group?_voltage: n/a
* ❌ temperature: n/a
* ...

### Decode Date
Credits: [show_tp_ec_bat_date() @ tp_smapi.c](https://github.com/linux-thinkpad/tp_smapi/blob/master/tp_smapi.c)

```bash
echo "98 44" | { read l h; v=$(( (0x$h<<8) | 0x$l )); printf "%04d-%02d-%02d\n" $(( (v>>9) + 1980 )) $(( (v>>5) & 0xF )) $(( v & 0x1F )); }
```
