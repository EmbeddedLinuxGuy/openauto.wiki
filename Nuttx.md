# Compiling NuttX

Download the NuttX source code from [http://nuttx.org/doku.php?id=downloads](http://nuttx.org/doku.php?id=downloads).

Download an arm-none toolchain.  For Ubuntu, follow the instructions [here](https://launchpad.net/~terry.guo/+archive/ubuntu/gcc-arm-embedded).
For general instructions, go [here](https://launchpad.net/gcc-arm-embedded).

You will need the following packages:
* gperf
* lex or flex
* yacc or bison

[Download the latest kconfig-frontends](http://ymorin.is-a-geek.org/download/kconfig-frontends/kconfig-frontends-3.10.0.0.tar.bz2).  `./configure && make && make install`

Run `ldconfig` (not sure if the directory you run it from matters).

Back in nuttx-code/nuttx, run `make menuconfig` and set Build Setup -> Build Host Platform to Linux.

#Flashing the Board

`sudo apt-get install autoconf libusb-1.0.0-dev pkg-config autotools-dev`

`git clone git://github.com/texane/stlink.git`

`./autogen.sh && ./configure && make`

# Building a toolchain to compile programs for NuttX?

http://sourceforge.net/p/nuttx/git/ci/master/tree/nuttx/README.txt

The NuttX source contains a large number of "canned" configuration profiles in nuttx/configs/.  We are initially using this board: STM32F4-DISCOVERY.  See the README file in the appropriate folder.  To copy configuration files to your project folder, you can run:

```
cd tools
./configure.sh <board-name>/<config-dir>
```

Ex:
```
./configure.sh stm32f429i-disco/usbmsc
./configure.sh stm32f4discovery/usbnsh
```

Use NuttX's hacked version of buildroot to build.  Install the following Ubuntu packages:
* g++
* bison
* flex
* gettext
* gperf
* libgmp-dev
* libmpfr-dev
* libmpc-dev
* libncurses-dev

buildroot's instructions say to unpack the buildroot package next to the NuttX folder, but buildroot itself indicates that it wants to be one folder deeper.  The NuttX package also comes with misc/buildroot next to nuttx, so I moved my downloaded version of buildroot there.

Ex:
```
cd nuttx-code/misc/buildroot
cp configs/cortexm4f-eabi-defconfig-4.7.3 .config
make oldconfig
make
```