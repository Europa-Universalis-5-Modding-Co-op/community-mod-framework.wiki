CMF provides helper effects for updating variable map entries. The vanilla `add_to_variable_map` effect does not overwrite an existing key — these helpers remove the key first, then add the new value.

## Use

All effects work in **any scope**. Each variant matches the corresponding vanilla variable map type.

### Country-Scoped Variable Map

```
cmf_change_variable_map = {
	name = my_map
	key = flag:my_key
	value = 42
}
```

### Local Variable Map

```
cmf_change_local_variable_map = {
	name = my_map
	key = flag:my_key
	value = 42
}
```

### Global Variable Map

```
cmf_change_global_variable_map = {
	name = my_map
	key = flag:my_key
	value = 42
}
```

| Arg | Description |
|-----|-------------|
| `name` | Variable map name |
| `key` | Map key (flag or scope) |
| `value` | New value (flag, scope, or literal) |

## Notes

- These are convenience wrappers around `remove_from_variable_map` + `add_to_variable_map` (and the local/global equivalents).
- Without the remove step, `add_to_variable_map` silently keeps the old value.
