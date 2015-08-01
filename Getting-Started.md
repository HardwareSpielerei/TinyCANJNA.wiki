# Getting Started with TinyCANJNA
First make sure that Windows and your [Tiny-CAN](http://www.mhs-elektronik.de/) dongle are installed correctly. This includes the Tiny-CAN for Windows (32/64 bit, version 3.02 or above). TinyCANJNA should find the DLL from the driver installation at runtime.

Supply jna.jar and jna-platform.jar from the download section of [Java Native Access (JNA)](https://github.com/twall/jna). Include them in the class path or Java build path respectively.

## Establishing communication to Tiny-CAN dongles
The [LibraryTest example program](https://github.com/HardwareSpielerei/TinyCANJNA/wiki/LibraryTest-example-program) explaines how to search for Tiny-CAN dongles and establish communication.

## Reading CAN messages
The [Logger demo application](https://github.com/HardwareSpielerei/TinyCANJNA/wiki/Logger-demo-application) listens to the CAN bus communication via TinyCANJNA and logs all messages to standard out. It demonstrates the usage of the receive call back feature.