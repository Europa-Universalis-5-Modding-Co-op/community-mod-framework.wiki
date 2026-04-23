CMF provides GUI data binding function macros that extend the built-in set of functions available in `.gui` files. Macros are defined in `loading_screen/data_binding/cmf_macros.txt` and are expanded at load time wherever they appear in a GUI expression.

## Logical Operators

CMF supplements the built-in `And`, `Or`, and `Not` boolean functions with three extended operators.

| Macro | Args | Returns | Description |
|-------|------|---------|-------------|
| `Nand(A, B)` | two booleans | boolean | True when A and B are **not both** true. Equivalent to `Not(And(A, B))`. |
| `Nor(A, B)` | two booleans | boolean | True when **neither** A nor B is true. Equivalent to `Not(Or(A, B))`. |
| `Xor(A, B)` | two booleans | boolean | True when **exactly one** of A or B is true. Equivalent to `And(Or(A, B), Nand(A, B))`. |

## Usage

Call the macros like any other GUI function, inside a `[...]` data binding expression:

```
visible = "[Nand(Foo, Bar)]"
visible = "[Nor(Foo, Bar)]"
visible = "[Xor(Foo, Bar)]"
```

### Example

Show a widget only when exactly one of two flags is set:

```
visible = "[Xor(Player.MakeScope.HasFlag('flag_a'), Player.MakeScope.HasFlag('flag_b'))]"
```
