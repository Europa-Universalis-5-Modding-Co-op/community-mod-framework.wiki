Any setting that has a `_on_changed` Scripted GUI callback can include an `is_shown` block to conditionally hide the setting row.

Since bool, dropdown, numeric, and slider settings are auto-applied and don't require a `_on_changed` callback, a setting without one is always visible. To add conditional visibility to these types, define a `_on_changed` callback with only an `is_shown` block (the `effect` block is optional):

```
cmm_example__example_toggle_on_changed = {
	scope = country

	is_shown = {
		# Only show this setting if another setting is enabled
		"variable_map(cmm|flag:cmm_example__some_other_setting)" = 1
	}
}
```

If you also need custom side effects, add an `effect` block alongside `is_shown`:

```
cmm_example__example_toggle_on_changed = {
	scope = country

	is_shown = {
		"variable_map(cmm|flag:cmm_example__some_other_setting)" = 1
	}

	effect = {
		# Your custom side effects here
	}
}
```

This works for all setting types that use Scripted GUI callbacks (everything except text settings).
