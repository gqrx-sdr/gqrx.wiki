Thanks to the device discovery API in gr-osmosdr, gqrx will automatically detect and enumerate supported devices attach to the computer. In most cases you can simply use the default device specification strings suggested by the driver, however, in some cases it can be of advantage to adjust the device strings for enhanced functionality or better performance. This page collects tips and tricks for configuring various devices.

The possible parameters used in the device strings are described on the GrOsmoSDR wiki page: http://sdr.osmocom.org/trac/wiki/GrOsmoSDR

_TODO: Add screenshot of I/O device selector_

## RTL-SDR

### Direct sample mode

To enable direct sampling mode (i.e. reception of 0-28 MHz) on RTL2832U-based devices add the following to the device string:

`direct_samp=1`

### Offset tuning

To enable offset tuning (non-zero IF) on dongles with E4000 tuner:

`offset_tune=1`

## USRP

### Sub-device

See [Specifying the Subdevice to Use](http://files.ettus.com/uhd_docs/manual/html/general.html#specifying-the-subdevice-to-use)

### USRP1 with LFRX

`subdev=B:A,type=usrp1,uhd`

### LO offset

[USRP](https://www.ettus.com/product) devices by [Ettus Research](http://www.ettus.com/) have a hardware feature to tune the local oscillator on the daughterboard. This can be used to move the intermediate frequency effectively moving most spurii out of the spectrum of interest (including the DC spike).

The following example uses 15.9 MHz LO offset on a USRP B100:

`label=wbx,type=b100,uhd,subdev=A:0,lo_offset=15.9e6`

References:
- [Feature announcement](https://groups.google.com/d/topic/gqrx/zkM5fWYbHwI/discussion) by Darren GØHWW. Also check out his [screenshots](http://www.g0hww.net/2012/11/advanced-tuning-for-uhd-in-gqrx.html).
- [Two-stage tuning process](http://files.ettus.com/uhd_docs/manual/html/general.html#two-stage-tuning-process "UHD - General Application Notes") section in the UHD manual.