# class Logs

Interface to the emulator logs.

## history: [ILog](#ilog)[]

All log records so far.

## enable(): void

Enable logging (induces performance overhead).

## disable(): void

Disables logging.

# interface ILog

Representation of a log record (https://docs.rs/log/latest/log/struct.Record.html).

## text: string

Log message

## level: string

Log verbosity level. One of `TRACE`, `DEBUG`, `INFO`, `WARN` or `ERROR`.

## location: string

place in the original code where this message was logged
