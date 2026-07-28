# CAN-DBC-Collection

A collection of CAN bus DBC files.

This is where I keep generalized vehicle and ECU protocols, plus anything I reverse
engineer going forward.

## Layout

```
<MAKE>/<MODEL>/<bus>.dbc
<MAKE>/<MODEL>/<bus>.xml
```

Currently **155 makes · 599 models · 789 DBCs**. Where a protocol was converted from
another format, the source file sits alongside the `.dbc`.

## Usage

```python
import cantools

db = cantools.database.load_file('BMW/F_Series/can1.dbc', strict=False)
print(db.decode_message(0x3F9, data))
```

`strict=False` is needed for some files — a few protocols intentionally define
overlapping signals, which strict DBC validators reject.
