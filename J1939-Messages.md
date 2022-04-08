The `RP1210.J1939` package contains functions and classes for generating and parsing J1939 messages, as well as functions that can assist in configuring an RP1210 adapter for connecting to a J1939 bus.

# Functions
## `toJ1939Message`
This function can be used to generate bytes for RP1210_SendMessage without the overhead of the `J1939Message` class.

```python
toJ1939Message(pgn, pri, sa, da, data, size = 0, how = 0) -> bytes
```

String arguments are read as base-10! If you want to provide an argument in base-16, do it as
an int or byte string.

RP1210_SendMessage J1939 format:
- PGN (3 bytes)
- Priority (1 byte)
- Source Address (1 byte)
- Destination Address (1 byte)
- Message Data (0 - 1785 byes)

Leaving `size = 0` to its default value will automatically determine message size based on len(data).

The `how` parameter determines whether your RP1210 adapter will send the message via RTS/CTS or BAM transport methods. If `how` is set to zero, it will automatically choose between message types, so you're usually best off leaving `how` to its default value of 0.

If you're not sure what to do with some of these arguments due to differences between PDU1 and
PDU2 messages, you can most likely get away with leaving irrelevant portions blank (set to 0);
your RP1210 adapter drivers will format the message for you (or just use the `J1939Message` class).

## `toJ1939Request`
Calls and returns `toJ1939Message()` with PGN = 0x00EA00 (with Destination Address set from `da` param). Will automatically size message size to 3 if `size = 3` param is left to its default value.
```python
toJ1939Request(pgn_requested, sa, da = 255, pri = 6, size = 3) -> bytes
```

## `getJ1939ProtocolString`
TODO

## `getJ1939ProtocolDescription`
TODO

# J1939Message Class
TODO

# J1939 Diagnostic Messages
Please see the [J1939 Diagnostic Messages](https://github.com/dfieschko/RP1210/wiki/J1939-Diagnostic-Messages) page.