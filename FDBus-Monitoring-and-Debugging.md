FDBus Monitor
===============
One of the amazing characteristic of FDBus is the ability to capturing all messages between clients and servers  (called endpoints), wherever the clients and servers are deployed. It is similiar to dbus monitor in d-bus which retrieves a copy of any message by connecting to dbus daemon. However, since dbus daemon is a center hub, it is nature to have the ability to capture all message. For FDBus, there is no center hub to forward message and endpoints are connected directly. Capturing message require all endpoints to send a copy of message to FDBus log server before sending to its destination.

Since most messages transmitted are in wire format and not convenience for read, they should be converted to human-readable string before sending to the log server. The `IFdbMsgBuilder::toString()` in C++ or `FdbusMessageEncoder.toString()` in Java are for this purpose. Converting message into string takes considerable CPU power; sending a copy of human-readable message to log server double the traffic on wire. Therefore it is only when log server is started and logging is really needed that a copy of human-readable message is sent to log server. If no message is logged, nothing is affected.

The following section show the usage of FDBus log server.

Usage:

**logsvc[ -q][ -p][ -b][ -s][ -f][ -o][ -c clipping_size][ -e ep1,ep2...][ -m host1,host2...][ -h]**

By default all messages are captured and printed to stdout. The following options control the selection of specific messages to be logged.

- -q: disable method call (request) to be logged
- -p: disable reply message to be logged
- -b: disable event broadcast message to be logged
- -s: disable event subscription message to be logged
- -f: disable all type of FDBus message to be logged
- -o: disable printing to stdout*
- -e: specify a list of endpoints separated by ','. Only message related to endpoints with name in the list are logged
- -n: specify a list of servers separated by ','. Only message related to servers with name in the list are logged
- -m: specify a list of hosts separated by ','. Only message related to hosts with name in the list are logged

The follow information will be printed

