# LibraryTest - an example program
Check [LibraryTest.java](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/test/LibraryTest.java) and you will see how easy TinyCANJNA can be used.

## Command line
`java -classpath "tinycanjna.jar;jna-4.1.0.jar;jna-platform-4.1.0.jar" de.hardwarespielerei.can.tinycan.test.LibraryTest`

Adapt the classpath to your local setup.

## List of known adapters
First the native [library](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/jna/NativeAccess.java) is loaded.

`Library.load();`

Then all known [adapters](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/Adapter.java) are provided as an [iterator](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/AdapterIterator.java).

`AdapterIterator adapters = new AdapterIterator();`

This example program iterates over all adapters to print a list to the standard output stream.

Unload the native library finally!

`Library.unload();`

## End of list
This example is at the same time a test. If it finds your Tiny-CAN dongle(s) everything runs fine.

# See also
* [[Getting Started|Getting-Started]]