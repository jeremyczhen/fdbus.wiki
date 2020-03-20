FDBus Monitor
===============
One of the amazing characteristic of FDBus is the ability to capturing all messages between clients and servers  (called endpoints), whatever hosts the clients and servers locate. If you have experience in `d-bus <https://dbus.freedesktop.org/doc/dbus-tutorial.html>`_ you will find it similar to dbus monitor which retrieves a copy of any message by connecting to dbus daemon. However, they work in total different way. Since dbus daemon is a centre hub, it is nature to have the ability to capture all message. For FDBus, there is no centre hub to forward message and endpoints are connected directly. Capturing message requires all endpoints to send a copy of message to FDBus log server before sending to its destination.

Since most messages transmitted are in wire format and not convenience for read, they should be converted to human-readable string before sending to the log server. The `IFdbMsgBuilder::toString()` in C++ or `FdbusMsgBuilder.toString()` in Java are for this purpose. Converting message into string takes considerable CPU power; sending a copy of human-readable message to log server double the traffic on wire. Therefore it is only when log server is started and logging is really needed that a copy of human-readable message is sent to log server. If no message is logged, nothing is affected.

The following section show the usage of FDBus log server.

Usage:

**logsvc[ -q][ -p][ -b][ -s][ -f][ -o][ -c clipping_size][ -e ep1,ep2...][ -m host1,host2...]**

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

Information with the following format will be printed for each FDBus message:

[F][`pid`@`host name`][`sender name`]->[`receiver name`][`server name`][`object id`][`msg type`][`msg code`][`serial number`][`payload size`][`timestamp`]

Note:
 - pid stands for pid of the sender process

Debug Trace
=============
The log server is also able to capture debug trace information triggered manually in program. The following API can be embedded in program to output trace log whenever needed:

- FDB_TLOG_D(_tag, ...): output trace log at debug level (lowest level)
- FDB_TLOG_I(_tag, ...): output trace log at information level
- FDB_TLOG_W(_tag, ...): output trace log at warning level
- FDB_TLOG_E(_tag, ...): output trace log at error level
- FDB_TLOG_F(_tag, ...): output trace log at fatal level (highest level)

"_tag" is a label indicating which component the log belongs to and can be any string.

You can insert above API in your program to output debug or trace log. The data will not be logged until log server is started. This is to guarantee that even though you capture lots of logs in your program, if log server is not launched to capture them, the logging is not activated and performance is not affected.

The log server mentioned before is not only able to capture FDBus message, but also able to capture trace log. By default all logs are captured, aggregated with FDBus messages and printed to stdout. The following options are dedicated to trace log:

**logsvc[ -l][ -d][ -t tag1,tag2][ -M host1,host2...]**

- -l: specify debug trace level: 0-verbose 1-debug 2-info 3-warning 4-error 5-fatal 6-silent
- -d: disable all trace log
- -t: specify a list of tags separated by ',' as white list for debug trace; only the log with tag falling in the list is allowed to be logged.
- -M: specify a list of host names separated by ',' as white list for debug trace; only the host with name falling in the list is allowed to logged

If you only want to print FDBus log, using the following command:

** logsvc -d **

The following command only capture trace log:

** logsvc -f **

Information with the following format will be printed for each trace log:

[D]`trace level`[`tag`-`pid`-`host name`][`timestamp`]

Note:
 - pid stands for pid of the process triggering the trace log

Log Viewer
===========
Essentially log server is a normal FDBus server and only one instance is valid. To start multiple instance to capture messages and trace logs, log viewer should be used. it connects to log server to get a copy of information from log server. This means log viewer will not work until log server is started. In this case log server can be started with output to stdout disabled and works at background as a daemon:

**logsvc -o**

Listing Servers
===============
The following command lists all services registered to FDBus.

**lssvc[ -f]**

If `-f` is specified, the command will not return; it keep monitoring services and printing online/drop status of each service immediately.

The services printed not only contains local services, but includes all services at connected hosts.
