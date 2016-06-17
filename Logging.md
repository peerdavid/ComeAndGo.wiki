# Loglevel Usage?
## Trace
 - This loglevel should help non devs (administrator), to analyze an error without using a debugger.
 - Log data, which will be sent over interfaces (REST, SOAP etc.). But **NEVER** log passwords.

## Debug
 - Logs the "happy path" through our application
 - Allows us, to show, that no error occurred for a given use case

## Information
 - Write log entry, if a given use case **finished**.

## Warning
 - Log errors, which could be solved automatically (Could not send data -> try again)

## Error
 - An error, which could not be solved automatically
 - This level will be sent to the administrator

## Fatal
 - The system crashed and can not be used anymore. Ex.: Database crash etc.