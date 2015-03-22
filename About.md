EJTAGproxy is a utility for connecting GNU debugger to [PIC32 microcontrollers](http://www.microchip.com/en_US/family/32bit/) via JTAG or ICSP adapter. It implements a standard GDB remote serial protocol.  It also can be used with Eclipse, DDD, Insight or other compatible debuggers.

Supported adapters:
  * [Microchip PICkit2](http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=1406&dDocName=en023805)
  * [Microchip PICkit3](http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=1406&dDocName=en538340) with scripting firmware (use [Scripting Tool](http://ww1.microchip.com/downloads/en/DeviceDoc/PICkit3%20Programmer%20Application%20v3.10.zip) to upgrade)
  * [Olimex ARM-USB-Tiny](http://www.olimex.com/dev/arm-usb-tiny.html) JTAG adapter
  * [Olimex ARM-USB-Tiny-H](http://www.olimex.com/dev/arm-usb-tiny-h.html) JTAG adapter
  * [Olimex ARM-USB-OCD-H](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-OCD-H/) JTAG adapter
  * [Olimex MIPS-USB-OCD-H](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-OCD-H/) JTAG adapter
  * [Bus Blaster v2](http://dangerousprototypes.com/docs/Bus_Blaster_v2_design_overview) JTAG adapter from Dangerous Prototypes
  * [Flyswatter](http://www.tincantools.com/product.php?productid=16134) JTAG adapter from TinCanTools

| ![pickit2.png](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/images/pickit2.png) | ![pickit3.png](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/images/pickit3.png) | ![arm-usb-tiny.png](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/images/arm-usb-tiny.png) |
|:------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------|

Please report all bugs on [issue tracker](http://code.google.com/p/ejtagproxy/issues/list).

# Download #
  * [ejtagproxy-1.0.zip](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/files/ejtagproxy-1.0.zip) (402 kb) - EJTAGproxy sources and Windows binary.
  * [insight-6.8-1-mipsel-linux.tgz](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/files/insight-6.8-1-mipsel-linux.tgz) - Insight and GDB 6.8-1 for MIPS32, linux binary
  * [insight-6.6-mipsel-mingw.zip](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/files/insight-6.6-mipsel-mingw.zip) - Insight and GDB 6.6 for MIPS32, windows binary, use with MinGW/Msys
  * [insight-6.6-src-mingw.zip](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/files/insight-6.6-src-mingw.zip) - Sources of Insight/GDB 6.6, with patches for MinGW


# Usage #
```
    ejtagproxy [options]
```

Options:
```
    -d, --daemon        run as daemon
    -p, --port=PORT     use the specified TCP port (default 2000)
    -D, --debug         output debug messages
```

To start a debug session:
  1. Run ejtagproxy.
  1. Attach a USB adapter to target board.
  1. Run gdb and connect to the PIC32 target:
```
    set remote hardware-breakpoint-limit 6
    set remote hardware-watchpoint-limit 2
    target remote localhost:2000
```

When gdb session is closed, ejtagproxy disconnects from the target board. You can use other tools, like pic32prog, to update the target software and then start a new gdb session.  No need to restart ejtagproxy between sessions.  You can safely run it as a daemon.

Example of GDB session is presented [here](Demo_gdb_session).

# Install #
To build on Linux or Mac OS X, run:
```
    cmake .
    make
    make install
```

In case you don't have cmake installed, you can use plain Unix makefile.
It might still need some modifications to adapt to your system:
```
    make -f make-unix
```

To build on Windows using MINGW compiler, run:
```
    gmake -f make-mingw
```

# Supported processors #
  * PIC32MX1xx/2xx family: mx110f016b, mx110f016c, mx110f016d, mx120f032b, mx120f032c, mx120f032d, mx130f064b, mx130f064c, mx130f064d, mx150f128b, mx150f128c, mx150f128d, mx210f016b, mx210f016c, mx210f016d, mx220f032b, mx220f032c, mx220f032d, mx230f064b, mx230f064c, mx230f064d, mx250f128b, mx250f128c, mx250f128d
  * PIC32MX3xx/4xx family: mx320f032h, mx320f064h, mx320f128h, mx320f128l, mx340f128h, mx340f128l, mx340f256h, mx340f512h, mx360f256l, mx360f512l, mx420f032h, mx440f128h, mx440f128l, mx440f256h, mx440f512h, mx460f256l, mx460f512l
  * PIC32MX5xx/6xx/7xx family: mx534f064h, mx534f064l, mx564f064h, mx564f064l, mx564f128h, mx564f128l, mx575f256h, mx575f256l, mx575f512h, mx575f512l, mx664f064h, mx664f064l, mx664f128h, mx664f128l, mx675f256h, mx675f256l, mx675f512h, mx675f512l, mx695f512h, mx695f512l, mx764f128h, mx764f128l, mx775f256h, mx775f256l, mx775f512h, mx775f512l, mx795f512h, mx795f512l

# History #
The utility is based on sources of:
  * [GDBproxy](http://gdbproxy.sourceforge.net/) project by Steve Underwood
  * [MCprog, MCremote](http://code.google.com/p/mcprog/), [MILprog](http://code.google.com/p/milprog/) and [PIC32prog](http://code.google.com/p/pic32prog/) projects by Serge Vakulenko
