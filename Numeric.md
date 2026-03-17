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

That's all that's needed -- CMM auto-applies the value when the player changes it.

### Optional Callback

If you need custom side effects when the value changes (e.g. syncing an alias or controlling [conditional visibility](Conditional-Visibility)), define a `_on_changed` Scripted GUI:

```
cmm_example__example_numeric_on_changed = {
	scope = country

	effect = {
		# Your custom side effects here
	}
}
```

You do **not** need to call any CMM helper inside the effect -- the value is already applied before your callback runs.
