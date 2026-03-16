![CMM Dropdown](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Dropdown.png)

You can create a dropdown using `cmm_register_dropdown_setting`:

```
cmm_example_register_mod = {
	cmm_register_dropdown_setting = {
		mod_id = cmm_example
		setting_id = example_dropdown
		tab_id = general
		group_id = general_values
		default_index = 1  # The default selected option (starting from 1)
		option_count = 3   # The total number of options
	}
}
```

Then add the Scripted GUI callback:

```
cmm_example__example_dropdown_on_changed = {
	scope = country

	effect = {
		cmm_apply_dropdown_change = {
			setting = cmm_example__example_dropdown
		}
	}
}
```

- `cmm_apply_dropdown_change` -- a CMM-provided helper that handles selection.

## Option Aliases

You can assign an alias to individual dropdown options. When that option is selected, a variable with the alias name is set (to `yes`). When a different option is selected, the alias variable is removed. This lets you check which option is active with `has_variable`:

```
cmm_example_register_mod = {
	cmm_register_dropdown_setting = {
		mod_id = cmm_example
		setting_id = example_dropdown
		tab_id = general
		group_id = general_values
		default_index = 1
		option_count = 3
	}

	# Option aliases: remove all, then set the active one
	remove_variable = using_feature_b
	remove_variable = using_feature_c
	if = {
		limit = { var:cmm_example__example_dropdown = 2 }
		set_variable = { name = using_feature_b value = yes }
	}
	if = {
		limit = { var:cmm_example__example_dropdown = 3 }
		set_variable = { name = using_feature_c value = yes }
	}
}
```

Add the same block in your `_on_changed` callback after `cmm_apply_dropdown_change`.

Then check the active option anywhere:

```
if = {
	limit = { has_variable = using_feature_b }
	# Option 2 is selected
}
```
