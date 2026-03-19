CMF provides a `cmf_suppress` effect to silence "used but never set" and "set but never used" engine warnings for variables and flags.

## Usage

Call `cmf_suppress` inside an `always = no` dead branch. Each call suppresses warnings for both `var:<name>` and `flag:<name>`, and marks the variable as set.

```
if = {
	limit = { always = no }
	cmf_suppress = { v = my_variable }
	cmf_suppress = { v = my_flag_name }
}
```

Group multiple calls in a single `if` block so the engine only evaluates `always = no` once:

```
# Good — one evaluation
if = {
	limit = { always = no }
	cmf_suppress = { v = foo }
	cmf_suppress = { v = bar }
	cmf_suppress = { v = baz }
}

# Bad — three evaluations
cmf_suppress = { v = foo }
cmf_suppress = { v = bar }
cmf_suppress = { v = baz }
```

## When to Use

Use `cmf_suppress` when the engine warns about a variable or flag that is legitimately used at runtime but can't be statically verified. Common cases:

- **Parameterized variables** — Names built from `$parameters$` that the engine can't trace across effect calls.
- **Conditional paths** — Variables set in one branch and read in another where the engine doesn't see the connection.
- **Temporary variables** — Local variables cleaned up with `remove_variable` that the engine reports as unused.

## Notes

- `cmf_suppress` handles both "is set but is never used." and "is used but is never set." warnings.
- Wrapping calls in `if = { limit = { always = no } }` is slightly more efficient since the engine evaluates the condition once instead of per call, but top-level calls work fine too.
- The engine log states "Use in unused scripted triggers and effects also does not count" — this is false. `cmf_suppress` works correctly even in effects that are never called.
- Scope: country.
