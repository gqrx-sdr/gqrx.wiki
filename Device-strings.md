Thanks to the device discovery API in gr-osmosdr, gqrx will automatically detect supported. In most cases you can simply use the default device strings suggested by the driver, however, in some cases it can be of advantage to tune the device strings for better performance. This page collects tips and tricks for configuring various devices.

_TODO: Add screenshot of I/O device selector_

_TODO: Describe the parameters_

## USRP

### Sub-device

_TBD_

### LO offset

[USRP](https://www.ettus.com/product) devices by [Ettus Research](http://www.ettus.com/) have a hardware feature to tune the local oscillator on the daughterboard. This can be used to move the intermediate frequency effectively moving most spurii out of the spectrum of interest (including the DC spike).

The following example uses 15.9 MHz LO offset on a USRP B100:

`label=wbx,type=b100,uhd,subdev=A:0,lo_offset=15.9e6`

See the [Two-stage tuning process](http://files.ettus.com/uhd_docs/manual/html/general.html#two-stage-tuning-process "UHD - General Application Notes") section in the UHD manual.