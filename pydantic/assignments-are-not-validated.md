# Pydantic does not validate assignments by default

## TL;DR
Pydantic validates the data when a model is created, not when a field is changed later. To validate changes too, set `validate_assignment=True` in the model configuration.

## Example

`quantity` must be an `int`, but after the model is created it accepts any value:

```python
from pydantic import BaseModel


class Order(BaseModel):
    id: int
    quantity: int


order = Order(id=1, quantity=5)
order.quantity = "five"  # no error

print(repr(order.quantity))
# 'five'
```

With `validate_assignment=True`, each assignment goes through the same validation as the constructor:

```python
from pydantic import BaseModel, ConfigDict, ValidationError


class Order(BaseModel):
    model_config = ConfigDict(validate_assignment=True)

    id: int
    quantity: int


order = Order(id=1, quantity=5)

order.quantity = "10"  # converted to int
print(repr(order.quantity))
# 10

try:
    order.quantity = "five"
except ValidationError as error:
    print(error.errors()[0]["msg"])
    # Input should be a valid integer, unable to parse string as an integer

print(order.quantity)  # the last valid value is kept
# 10
```

Tested with Python 3.14 and Pydantic 2.14.

## Why it matters
A model that was valid when it was created can become invalid later, and the error may only appear far from the line that caused it.

- Use `validate_assignment=True` when the code changes fields after creating the model.
- If the model should not change, use `frozen=True` instead. Any assignment then raises an error.
- A type checker such as mypy also reports `order.quantity = "five"`, but only for code it can analyze.

The common pitfall is to expect `validate_assignment=True` to cover every change. It only runs when a field is assigned. Changing a list in place, as in `order.tags.append(123)` on a `list[str]` field, is still not validated.

## Source
- [Pydantic: Configuration, `validate_assignment`](https://pydantic.dev/docs/validation/latest/api/pydantic/config/)
- [Pydantic: Models](https://pydantic.dev/docs/validation/latest/concepts/models/)
