# Numeric

![CMM Numeric](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Numeric.png)

You can create a numeric stepper using `cmm_register_numeric_setting`:

```
cmm_example_register_mod = {
	cmm_register_numeric_setting = {
		mod_id = cmm_example
		setting_id = example_numeric
		tab_id = general
		group_id = general_values
		default_value = 5 # Starting value
		min_value = 0     # Minimum value
		max_value = 10    # Maximum value
		step_value = 1    # Step size
	}
}
```

- `default_value` -- the initial value.
- `min_value` / `max_value` -- the allowed range.
- `step_value` -- how much the value changes per click. Ctrl+click changes by 5x the step, and shift+click jumps to min or max.

Then add the Scripted GUI callback:

```
cmm_example__example_numeric_on_changed = {
	scope = country

	effect = {
		cmm_apply_numeric_change = {
			setting = cmm_example__example_numeric
		}
		# optional custom logic
	}
}
```

- `cmm_apply_numeric_change` -- a CMM-provided helper that handles the value change based on the click modifier.

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]`.

```
if = {
	limit = {
		var:cmm_example__example_numeric > 5
	}
	# This will run if the value is greater than 5.
}
```
