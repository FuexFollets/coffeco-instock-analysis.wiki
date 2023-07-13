# SQLColumn

A representation of SQLite columns.

## Fields
All fields correspond to their SQLite. See official SQLite documentation for the functionality of these fields.

```py
__str__() -> str:
__repr__() -> str:

simple_str() -> str:
```
String representation functions. `simple_str` returns a string only containing the column name and data type.