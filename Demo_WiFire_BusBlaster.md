# GDB session with chipKIT Wi-Fire board and Bus Blaster

For this demo, you will need:

 * A Linux workstation.

 * [chipKIT Wi-Fire](https://store.digilentinc.com/chipkit-wi-fire-wifi-enabled-mz-microcontroller-board/) board with some application programmed. Fir this demo I use a [LiteBSD](http://litebsd.org) kernel programmed into PIC32 Flash memory, and filesystem installed onto micro-SD card.

 * [Bus Blaster for MIPS](https://www.seeedstudio.com/Bus-Blaster-V3c-for-MIPS-Kit-p-2258.html) as EJTag-to-USB adapter.

 * Two mini-USB cables to connect the Wi-Fire board and Bus Blaster to the Linux workstation.

 * GDB from [MIPS Codescape GNU Toolchain, MTI Bare Metal release](https://codescape.mips.com/components/toolchain/2018.09-03/downloads.html).

## 1. Attach Bus Blaster to the target board

Connect the Bus Blaster via a flat cable and a 14-to-6 pin adapter to the JTAG connector at the Wi-Fire board.

![Wi-Fire and Bus Blaster](https://raw.githubusercontent.com/wiki/sergev/ejtagproxy/images/wifire-busblaster.jpg)

## 2. Connect USB cables

Plug in the mini-USB cables into your Linux workstation. The devices should be visible in Linux as:
```
$ lsusb
Bus 002 Device 040: ID 0403:6001 Future Technology Devices International, Ltd FT232 USB-Serial (UART) IC
Bus 002 Device 041: ID 0403:6010 Future Technology Devices International, Ltd FT2232C Dual USB-UART/FIFO IC
```

## 3. Activate your application

In this demo, we log into LiteBSD on PIC32, and run a vmstat utility.
A console is available as serial port /dev/ttyUSB0, with speed 115200 bits/sec:
```
$ kermit -c -l /dev/ttyUSB0 -b 115200

4.4BSD-Lite (bsd.net) (console)

login: root
/root # vmstat 1
 procs --memory---  ---------page---------- disk ---faults--- --cpu---
 r b w   avm   fre  flt  re  pi  po  fr  sr sd0   in   sy  cs us sy id
 0 0 0 12968    16  294  15  84  25   0 110 143  104  150 289 17 18 64
 0 0 0 12972    20    8   1   4   2   0   8   3  129   19  21  0  1 99
...

```

## 4. Invoke ejtagproxy

Create a new terminal window on Linux and start ejtagproxy utility.
It creates a TCP socket with port 2000 and waits for GDB to connect:
```
$ ejtagproxy
GDB proxy for Microchip PIC32 processors, Version 1.0.34
...
ejtagproxy: waiting on TCP port 2000
```

Ejtagroxy will translate GDB requests via Bas Blaster to the target PIC32 processor.

## 5. Start GDB

In case you have an ELF binary of your application - use it when starting GDB.
Without it, GDB has no clue about names and addresses in your program, and
all function names will be printed as '??'.

Here I use 'vmunix.elf', a binary file of LiteBSD kernel.
```
$ mips-mti-elf-gdb vmunix.elf
GNU gdb (Codescape GNU Tools 2019.02-01 for MIPS MTI Bare Metal) 7.9.1
...
Reading symbols from vmunix.elf...done.
(gdb) _
```
GDB started, but not connected to the target board yet.

Let's connect, but first, we need to provide information about endianness
and number of breakpoints and watchpoints supported by target hardware.
You need to know these in advance, say from PIC32 documentation:
```
(gdb) set endian little
The target is assumed to be little endian
(gdb) set remote hardware-breakpoint-limit 6
(gdb) set remote hardware-watchpoint-limit 2
(gdb) target remote localhost:2000
Remote debugging using localhost:2000
0x9d00197c in idle ()
(gdb) _
```

The debugger has been connected and stopped the PIC32 processor.
In ejtagproxy window, you can see the details about the target hardware:
```
ejtagproxy: connected
adapter: Dangerous Prototypes Bus Blaster, id 0403:6010
processor: Microchip PIC32MZ2048ECG100
processor: reset occured
hardware: 8 breakpoints, 4 watchpoints
oscillator: internal Fast RC
```

Let allow the target system to run:
```
(gdb) c
Continuing.
```

Press ^C to stop the target processor:
```
^C
Program received signal SIGTRAP, Trace/breakpoint trap.
0x9d00197c in idle ()
(gdb) _
```

Single-step by a few instructions, and then print the current instruction:
```
(gdb) si
0x9d000200 in _interrupt_vector ()
(gdb) si
0x9d000204 in _interrupt_vector ()
(gdb) si
0x9d000208 in _interrupt_vector ()
(gdb) si
0x9d000210 in _interrupt_vector ()
(gdb) x/i $pc
=> 0x9d000210 <_interrupt_vector+16>:   j   0x9d000468 <kern_interrupt>
   0x9d000214 <_interrupt_vector+20>:   nop
(gdb) _
```

Show registers:
```
(gdb) i reg
          zero       at       v0       v1       a0       a1       a2       a3
 R0   00000000 a0000000 00000000 00004bbb c0106000 00000800 591b9a64 00000000
            t0       t1       t2       t3       t4       t5       t6       t7
 R8   00000000 00000000 00004bbc 00000000 00000000 00000000 00000000 00000000
            s0       s1       s2       s3       s4       s5       s6       s7
 R16  c0106000 00000001 c010e600 00000000 a0000878 c0106100 00412c9c 00410000
            t8       t9       k0       k1       gp       sp       s8       ra
 R24  00000001 00000000 00000000 9d00197c a0000000 ffffdf00 00410000 9d00b074
            sr       lo       hi      bad    cause       pc
      00000003 851f6cb8 0000ce2b c010a509 40801800 9d000210
(gdb) _
```

Continue execution again:
```
(gdb) c
Continuing.
```

And so on.
