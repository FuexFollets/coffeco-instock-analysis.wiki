# SQLDataType

Methods:

```py
from_string(string: str) -> SQLDataType
```

Returns the SQLDataType enum member which is associated with the input. The input is a SQL type.

```py
from_type(string: str) -> SQLDataType
```
Same as `from_string(string: str)` but takes a python type as input.

```py
members() -> Iterable[SQLDataType]
```

Returns a list of all enum members.