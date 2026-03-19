Any CMM setting or CMF element (action bar buttons) can optionally use a Scripted GUI for dynamic visibility or enabled state.

## CMM Settings

Create a Scripted GUI named `[Your_Mod_ID]__[Your_Setting_ID]_on_changed` with an `is_shown` block to conditionally hide a setting:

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

Text settings (which use a scripted effect callback) do not support conditional visibility.

## Action Bar Buttons

Create a Scripted GUI named the same as the element and register it with `cmf_register_scripted_gui`:

```
# In your on_game_start or registration effect, after cmf_add_action_bar_element:
cmf_register_scripted_gui = {
	element = cmf_action_bar_element_example
}
```

```
cmf_action_bar_element_example = {
	scope = country

	is_valid = {
		# Optional: button is greyed out when this returns false
	}

	is_shown = {
		# Optional: button is hidden when this returns false
	}
}
```

No `effect` block is needed — button clicks are handled via `cmf_on_callback`.
