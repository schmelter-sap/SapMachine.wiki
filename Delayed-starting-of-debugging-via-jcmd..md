# Feature Request

## Description
The jdwp debugging agent allows the debugging to be started delayed since a long time ago. Specifically you can start the debugging when specific exceptions are thrown via the onthrow=&lt;exception> option or if any exception is not caught via the onuncaught=y option. We propose a third way to start up debugging delayed, namely via an a jcmd command.

The user has to specify the oncmd=y option on the jdwp command line. Analog to the onthrow/onuncaught options, it requires server=y too (which is required indirectly for onthrow/onuncaught, since they require the launch= option to be set, which is only supported for the server=y case). If the option is set, debugging is not directly fully initialized. The user can then really start the debugging via the VM.start_java_debugging jcmd later. Using the jcmd later again will have no impact, since debugging was already started.

## Implementation
The implementation is mostly analog to the onthrow and onuncuaght options. We avoid the direct call to initialize() by setting the initOnStartup variable to JNI_FALSE. When the startup of the backend is later requested via the VM.start_java_debugging jcmd, we check if oncmd=y was given and the initialize method was not yet called. If true, we call the initialize method, which will fully start the debugging backend, including the transports. Note that the initialize() method currently requires a JVMTI event type to be supplied, for which later an event is created to put in the event queue. Since we don't need this, we supply an invalid event type and filter it out in the initialize method. Alternatively sending a VM_INIT event seems to work fine too.

We have to call from the hotspot code to the jdwp agent to trigger the startup. Do do this we have opted to include an exported JNI function in the jdwp agent with a specific name. The jcmd handler in the hotspot then iterates all loaded agents and looks for one called "jdwp". Then we check if this agent has exported the debugInit_startDebuggingViaCommand function. If yes, we use this method to start the debugging.

The VM.start_java_debugging jcmd will print an error message if the debugInit_startDebuggingViaCommand could not be found in a jdwp agent or if then oncmd option was not set to y. Otherwise it will indicate if the debugging was started for the first time or was already started. In both cases we also include the transport name and address, so the user knows how to connect to the VM.

## Alternative implementations
Instead of finding the debugInit_startDebuggingViaCommand in the agent libraries, the debugging agent could register a pointer to the function by calling a specific Java method. We opted not to do it because a function pointer (especially when calling between libraries) might not be a simple pointer. And since we cannot call Java in the Agent_OnLoad() function, there is no naturally called function to register the pointer (one could use a different callback for VM_INIT to circumvent this).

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
