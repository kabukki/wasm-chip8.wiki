# Logs

## class Logs

Interface to the emulator logs.

#### history:[ILog](#ilog)[]

All log records so far. Logs have the following properties:
- `text`: log message
- `level`: log verbosity level
- `location`: place in the code where this message was logged

#### enable(): void

Enable logging (induces performance overhead).

#### disable(): void

Disables logging.

## interface ILog
