# Introduction to Logging

## Log Levels

A log level is a tag that marks how important or urgent a log message is. Most
technologies follows a standard set of log levels: DEBUG, INFO, WARNING, ERROR, and
FATAL. These are part of an established hierarchy rooted in unix syslog standards.

Log on different levels and choose the proper ones:

| log level      | when to use                                      |
| -------------- | ------------------------------------------------ |
| TRACE          | Deep dive into the execution path.               |
| DEBUG          | Diagnostics logs for troubleshooting.            |
| INFO           | Operational milestones and routine events.       |
| WARNING        | When something looks of but is still running.    |
| ERROR          | Something broke but the system is still running. |
| FATAL/CRITICAL | When the system can not recover                  |

Some examples are:

```txt
logger.info("Server started on port 8080")
logger.warning("Memory usage at 85%")
logger.error("Database connection failed")
```

> 👀 TRACE provides more granular execution details than DEBUG.

```txt
TRACE: Entering UserService.get_user(id=42)
DEBUG: Database connection established
DEBUG: User 42 retrieved successfully
TRACE: Exiting UserService.get_user()
```

Each of these log levels carries an intent. INFO is a routine, WARNING suggests that you
should check something soon, and error means something has got broken and you should fix
it.

### Hierarchy

Every logging framework follows a severity hierarchy. This would allow log filtering,
and when you set the logging level of the logger to a specific level, the levels lower
than the specified level won't get logged.

1. FATAL
2. ERROR
3. WARN
4. INFO
5. DEBUG
6. TRACE

Beside above levels, other systems define can and did define their own log levels, for
example syslog include levels such as ALERT, EMERGENCY, and CRITICAL. You also may see
NOTICE and AUDIT levels too.

### FATAL

FATAL signals that the application has hit a state that it can not recover from; a hard
failure. There are no fallbacks, no retries, and no degrade mode.

**When to use FATAL?** Some examples are:

- Database is unreachable on startup.
- Configuration is not parsable.
- Memory is exhausted and the process can not continue.
- A required dependency failed to initialize.

### ERROR

Error signals that something is broken but the system is still running. This tells that
the system is still running but it is probably in a degraded state.
