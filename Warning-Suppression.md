CMF provides a `cmf_suppress` effect to silence "used but never set" and "set but never used" engine warnings for variables and flags.

## Usage

`cmf_suppress` takes a single argument `v`, the flag or variable name. It does nothing at runtime, so you can call it anywhere.

```
cmf_suppress = { v = my_variable }
cmf_suppress = { v = my_flag_name }
```

Group multiple calls in a single `if` block so the engine only evaluates `always = no` once:

```
if = {
	limit = { always = no }
	cmf_suppress = { v = foo }
	cmf_suppress = { v = bar }
	cmf_suppress = { v = baz }
}
```

## When to Use

Use `cmf_suppress` when the engine warns about a variable or flag that is legitimately used at runtime but can't be statically verified. Common cases:

- **Parameterized variables** - Names built from `$parameters$` that the engine can't trace across effect calls.
- **Conditional paths** - Variables set in one branch and read in another where the engine doesn't see the connection.
- **Temporary variables** - Local variables cleaned up with `remove_variable` that the engine reports as unused.

## Note
- The engine log states "Use in unused scripted triggers and effects also does not count". This is false. `cmf_suppress` works correctly even in effects that are never called.