Description:

The jdwp debugging agent allows the debugging to be started delayed since a long time. Specifically you can start the debugging when specific exceptions are thrown via the onthrow=< exception > option or if any exception is not caught via the onuncaught=y option. We propose a third way to start up debugging delayed, namely via an a jcmd command.

The user has to specify the oncmd=y option on the jdwp command line. Analog to the onthrow/onuncaught options, it requires server=y too (which is required indirectly for onthrow/onuncaught, since they require the launch= option to be set, which is only supported for the server=y case). If the option is set, debugging is not directly initialized but only delayed (if at all). The user can then really start the debugging via the VM.start_java_debugging jcmd later. Using the jcmd later again will have no impact, since debugging was already started.

Note that the jdwp agent has to add all needed JVMTI capabilities on startup, so even if debugging is never enabled, a performance impact will be present, but it will be smaller than when debugging is later initialized.


***

# CSR

## Summary
A new option to the jdwp agent (oncmd=y|n) is required to enable the delayed start of debugging via a jcmd commando.

## Problem
There already exist two jdwp agent options (onthrow and onuncaught) which allow the debugging to be started delayed, when a specific error occurs. But in situations where it is easier to detect a error condition from outside the VM (e.g. because a health check failed), one cannot start the debugging delayed.

## Solution
An additional option for the jdwp agent, which when enabled delays the starting of the debugging backend until requested via a jcmd command. Like in case of the onthrow and onuncaught options, when the oncmd=y option is given, the debugger backend does not starts up directly. This happens later (if at all) when the user requests it via the VM.start_java_debugging jcmd.

In contrast to the oncaught and onthrow options, the oncmd option does not requires the launch option to be set too, since whoever will trigger the start of the debugging from the outside can launch whatever he wants. In fact, we do not allow a launch to be specified with oncmd=y.

Analog to the oncaught and onthrow options, we only support oncmd=y when the backend is a server (server=y). For the oncaught and onthrow options this is an indirect requirement of having to have launch= specified, which is only supported for the server mode.

## Specification