# Conditional Visibility

Any setting's Scripted GUI callback can include an optional `is_shown` block to conditionally hide the setting row:

```
cmm_example__example_toggle_on_changed = {
	scope = country

	is_shown = {
		# Only show this setting if another setting is enabled
		var:cmm_example__some_other_setting = 1
	}

	effect = {
		cmm_toggle_bool_setting = {
			setting = cmm_example__example_toggle
		}
	}
}
```

This works for all setting types that use Scripted GUI callbacks (everything except text settings).
