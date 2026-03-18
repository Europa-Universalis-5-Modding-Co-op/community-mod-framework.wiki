You can conditionally hide any setting by creating a Scripted GUI with an `is_shown` block. The Scripted GUI must be named `[Your_Mod_ID]__[Your_Setting_ID]_on_changed`:

```
cmm_example__example_toggle_on_changed = {
	scope = country

	is_shown = {
		# Only show this setting if another setting is enabled
		"variable_map(cmm|flag:cmm_example__some_other_setting)" >= 1
	}
}
```

No `effect` block is needed — the setting value is handled automatically by CMM's auto-apply system. The Scripted GUI is purely a visibility container.

For [settings lists](Settings-List), the `_on_changed` Scripted GUI already exists (it's required for `cmm_apply_list_change`). Add `is_shown` to it:

```
cmm_example__example_list_on_changed = {
	scope = country

	is_shown = {
		# condition
	}

	effect = {
		cmm_apply_list_change = {
			setting = cmm_example__example_list
		}
	}
}
```

This works for all setting types that use Scripted GUI callbacks. Text settings (which use a scripted effect callback) do not support conditional visibility.
