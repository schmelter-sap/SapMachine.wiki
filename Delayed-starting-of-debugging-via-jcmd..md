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
The new jdwp agent option shall be oncmd. It is a boolean option and can have the values 'y' if enabled or 'n' is disabled.

By default the option is not enabled.

If the oncmd option is enabled, the launch option of the jdwp agent must not be set. If launch is set, the agent exits with an error message.

If the oncmd option is enabled, the server mode of the jdwp agent must be enabled via server=y. If this is not the case, the agent exists with an error message.

If the oncmd option is enabled, the debugging backend only requests the needed JVMTI capabilities, but does not already fully initialized itseld. In particular, it will not yet start the transports and activate the JVMTI capabilities it needs for debugging. This is the same behaviour as when the jdwp agent options onthrow or onuncaught were given. The full start of the debugging backend will only be performed if a user issues the VM.start_java_debugging jcmd. Only the first command starts the debugging backend fully. All further commands just report that the backend was already started.

If the oncmd option is not enabled, the VM.start_java_debugging jcmd reports that it could not start debugging.
