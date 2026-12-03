# Python type hints are not enforced at runtime

## TL;DR
Python does not check type hints when the code runs. They only have an effect when a tool reads them: a type checker such as mypy before execution, or a library such as Pydantic during execution.

## Example

`quantity` is annotated as `int`, but Python accepts a string and returns a wrong result without raising an error:

```python
# stock.py
def double_order(quantity: int) -> int:
    return quantity * 2


print(double_order(5))    # 10
print(double_order("5"))  # 55
```

mypy finds the mistake without running the code:

```text
$ mypy stock.py
stock.py:7: error: Argument 1 to "double_order" has incompatible type "str"; expected "int"  [arg-type]
```

Pydantic reads the same kind of annotation at runtime. It converts the value when it can and raises an error when it cannot:

```python
from pydantic import BaseModel, ValidationError


class Order(BaseModel):
    quantity: int


print(Order(quantity="5").quantity * 2)  # 10

try:
    Order(quantity="five")
except ValidationError as error:
    print(error.errors()[0]["msg"])
    # Input should be a valid integer, unable to parse string as an integer
```

Tested with Python 3.14, mypy 2.4 and Pydantic 2.14.

## Why it matters
- **Inside the codebase**, run a type checker in the editor and in CI. Without one, a wrong hint can go unnoticed.
- **At the boundaries** (API requests, files, environment variables), validate at runtime. A type checker cannot know what data will arrive. FastAPI does this for requests, using Pydantic.

The common pitfall is to treat `quantity: int` as a guarantee. It is a statement of intent until something checks it.

## Source
- [FastAPI: Python Types Intro](https://fastapi.tiangolo.com/python-types/)
- [Python docs: typing](https://docs.python.org/3/library/typing.html)
- [Pydantic: Models](https://pydantic.dev/docs/validation/latest/concepts/models/)
