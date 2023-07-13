# Model

The `Model` class is used to implemented SQL tables. It can also be used to insert and export rows while retaining field name and types which are known at compile time.

## Example
```py
class MySQLModel(Model, sql_table_name = "example"):
    name: str
    age: int
    car_gpm: float
```

No other methods are needed in this class. Automatically, the methods `__hash__`, `__eq__`, `__repr__`, `__str__` are implemented as well as other automatic dataclass methods.

If we wanted to create a table using this model, we could run the function `to_sql_table() -> SQLTable`. This table scheme could then be added to a database using `SQLDatabase.create_table(sqltable: SQLTable)`

We can create an instance of the class `MySQLModel` by running the code
```py
bob = MySQLModel("bob", 20, 25.7)
```

Finally, we can add `bob` into the SQL table with

```py
example_sql_table.insert_row(bob)
```

Additionally, we can export rows with this model by running
```py
values: list[MySQLModel] = example_sql_table.query_values(export_model=MySQLModel)
```

# Methods
```py
to_sql_table() -> SQLTable
```
Returns a SQLTable based on the fields which are specified in the model.