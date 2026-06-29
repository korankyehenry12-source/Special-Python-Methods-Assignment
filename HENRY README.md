# Python Special Methods



## What's Inside

| Method | Does What | Example |
|--------|-----------|---------|
| `__init__` | Constructor | `Fish` with name and species |
| `__str__` | Pretty print | `Game` title and genre |
| `__repr__` | Debug info | Recreate the `Game` |
| `__len__` | Length | `Drawer` item count |
| `__eq__` | Equal check | `Player` by tag |
| `__add__` | Addition | `Vector` 3D addition |
| `__sub__` | Subtraction | `Vector` 3D subtraction |
| `__mul__` | Multiply | `Vector` scaling |
| `__getitem__` | Index access | `Stack` items |
| `__setitem__` | Index update | Edit `Stack` |
| `__contains__` | Check `in` | `Shelf` books |
| `__call__` | Call like function | `Formatter` text |
| `__iter__` | Loop with `for` | `Ranger` sequence |
| `__next__` | Next item | Continue ranger |
| `__bool__` | True/False | `Purse` has money? |
| `__del__` | Cleanup hint | `TempCache` |

## Run It

```bash
pip install notebook
jupyter notebook Python_Special_Methods_C.ipynb
```

## Quick Example

```python
class Vector:
    def __init__(self, x, y, z):
        self.x, self.y, self.z = x, y, z

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y, self.z + other.z)

    def __str__(self):
        return f"({self.x}, {self.y}, {self.z})"

v1 = Vector(1, 2, 3)
v2 = Vector(4, 5, 6)
print(v1 + v2)  # (5, 7, 9)
```



## License

MIT
