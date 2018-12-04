Description:

The jdwp debugging agent allows the debugging to be started delayed since a long time. Specifically you can start the debugging when specific exceptions are thrown via the onthrow=< exception > option or if any exception is not caught via the onuncaught=y option. We propose a third way to start up debugging delayed, namely via an a jcmd command.

The user has to specify the oncmd=y option on the jdwp command line. Analog to the onthrow/onuncaught options, it requires server=y too (which is required indirectly for onthrow/onuncaught, since they require the launch= option to be set, which is only supported for the server=y case). If the option is set, debugging is not directly initialized but only delayed (if at all). The user can then really start the debugging via the VM.start_java_debugging jcmd later. Using the jcmd later again will have no impact, since debugging was already started.

Note that the jdwp agent has to add all needed JVMTI capabilities on startup, so even if debugging is never enabled, a performance impact will be present, but it will be smaller than when debugging is later initialized.