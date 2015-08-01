# Logger demo application
[Logger.java](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/util/Logger.java) listens to the CAN bus communication via TinyCANJNA and logs all messages to standard out. It demonstrates the usage of the receive call back feature.

## Command line
`java -classpath "tinycanjna.jar;jna-4.1.0.jar;jna-platform-4.1.0.jar" de.hardwarespielerei.can.tinycan.util.Logger.java`

Adapt the classpath to your local setup.

### Options

Use the following command line options to configure Logger:
* `-bitrate <bitrate>`: valid [bitrates](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/Bitrate.java) are "10kbps", "20kbps", "50kbps", "100kbps", "250kbps", "500kbps", "800kbps", "1Mbps" and the corresponding numerical values (10 .. 1000)
* `-mode CALLBACK`: read CAN messages using the read call back feature (default)
* `-mode LOOP`: poll CAN messages in a loop
* `-sn <serial number>`: use Tiny-CAN with this serial number (optional)

## Search for adapter to use
First the native [library](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/jna/NativeAccess.java) is loaded.

`Library.load();`

If the serial number is provided as command line option, the corresponding [adapter](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/Adapter.java) is taken from the [AdapterIterator](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/AdapterIterator.java).

`Adapter adapterToUse = null; [...]
adapterToUse = new AdapterIterator().next(serialNumber);`

Otherwise the first [adapter](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/Adapter.java) is used.

`Adapter adapterToUse = null; [...]
adapterToUse = new AdapterIterator().next();`

Then the [channel](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/Channel.java) to the Tiny-CAN [adapter](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/Adapter.java) is opened to start communication.

`Channel channel = adapterToUse.openChannel(bitrate);`

The main program uses a ShutdownHook to terminate properly after Control-C is pressed. It closes the channel and unloads the native library while shutting down.

`ShutdownHook shutdownHook = new ShutdownHook(channel);
Runtime.getRuntime().addShutdownHook(shutdownHook);`

## Initialization of the logger
In CALLBACK mode the [receive callback](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/ReceiveCallback.java) is constructed and registered with the channel.

`channel.setReceiveCallBack(new LogReceiveCallback());`

## Receiving CAN messages via receive callback
The private class LogReceiveCallback implements the [ReceiveCallback](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/ReceiveCallback.java) interface. The callback method of LogReceiveCallback receives the message as its parameter and can print it to the logging stream.

`public void callback(CANMessage msg)
{
	System.out.println("[" + new Date(System.currentTimeMillis())
	+ "][MSGRECEIVE]");
	System.out.println(msg);
}`

## Receiving CAN messages in a loop
In LOOP mode the main loop tries to read messages from the CAN bus.

`CANMessage msg = channel.read();`

Note the exception handling: A [NoMessageException](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/NoMessageException.java) is thrown if no CAN message was received. Other [TinyCANExceptions](https://github.com/HardwareSpielerei/TinyCANJNA/blob/master/TinyCANJNA/src/de/hardwarespielerei/can/tinycan/TinyCANException.java) have to be handled.

# See also
* [[Getting Started|Getting-Started]]