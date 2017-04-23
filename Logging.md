Coyote DX uses a category logger as opposed to popular level-based logging.

### Logger Choice
Some will question the choice to use our own logger when there are so many well established loggers out there.

1. First, we wanted logging configuration in one place, the configuration file along with the rest of the configuration. The use of external XML or property files became too difficult to manage. It was desired to have a set of logging behaviors for each job, not the entire application. Constantly locating and updating the logging configuration files was too intrusive and not granular enough.
1. The logger needed to support event categories, not levels. The ability to toggle an entire category of events (e.g., Security, SOAP, Parsing, Marshaling, etc.) makes it far easier to scan for messages in the problem domain. Turning on debug logging created far more messages than were necessary. Such large volumes of logs required the use of other tools to search through voluminous debug data. 
1. Simplicity, we wanted very simple access to logging functions.
1. Programmatic configuration; we wanted the ability to control all aspects of logging from within the run time process, in a simple, intuitive manner.
1. The logging needed to be compatible with dynamic management, the ability to control logging while the components are running.
1. The logger needed to be simple to use and to expand.

Besides, it just so happens the logging tools we wrote in 2001 did all of this in just a handful of classes.

# Categories

There are 7 categories of events the logger is designed to support: Fatal, Error, Warning, Notice, Information, Debug, and Trace. it is possible to turn on Trace events without enabling Debug or Informational events.

The developer can also register new categories of events at runtime allowing each application to have its own categories of events.

### FATAL
The name of the category of events where an unexpected event has occurred and all or part of the thread of execution can not continue. Operator intervention is required.

### ERROR
The system will not run as planned, operation will continue. Corrective action has been taken by the system.

### WARN
The name of the category of events where an unexpected event has occurred but execution can continue while operations may not produce the expected results.

### NOTICE
Stronger than informational events, the NOTICE category strives to rise above the noisy, verbose INFO events to get the attention of operations. Notice should be taken, but nothing is is wrong.

### TRACE
The name of the category of events where an expected event has occurred and additional (very verbose) information will be displayed including the location in the code where the event occurred.

### DEBUG
The name of the category of events where an expected event has occurred and additional (verbose) information will be displayed.This category of messages are intended to provide details for troubleshooting problems.

### INFO
This category of log messages are intended to provide feedback to the operator as to the steps being taken. They are just status messages with very little detail. These messages are often equated with verbose feedback.