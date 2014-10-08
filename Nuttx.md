http://sourceforge.net/p/nuttx/git/ci/master/tree/nuttx/README.txt

The NuttX source contains a large number of "canned" configuration profiles in nuttx/configs/.  We are initially using this board: STM32F4-DISCOVERY.  See the README file in the appropriate folder.  To copy configuration files to your project folder, you can run:

`./configure.sh <board-name>/<config-dir>`

Use NuttX's hacked version of buildroot to build.  Music have g++ installed.

buildroot's instructions say to unpack the buildroot package next to the NuttX folder, but buildroot itself indicates that it wants to be one folder deeper.  The NuttX package also comes with misc/buildroot next to nuttx...