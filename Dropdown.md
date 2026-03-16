# Dropdown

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

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]`, storing the selected option ordinal (starting from 1).

```
if = {
	limit = {
		var:cmm_example__example_dropdown = 1
	}
	# This will run if the dropdown has the first option selected.
}
```
