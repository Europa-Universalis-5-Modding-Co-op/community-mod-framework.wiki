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

That's all that's needed -- CMM auto-applies the selected option when the player changes it.

### Optional Callback

If you need custom side effects when the dropdown changes (e.g. syncing an alias or controlling [conditional visibility](Conditional-Visibility)), define a `_on_changed` Scripted GUI:

```
cmm_example__example_dropdown_on_changed = {
	scope = country

	effect = {
		# Your custom side effects here
	}
}
```

You do **not** need to call any CMM helper inside the effect -- the value is already applied before your callback runs.

Individual dropdown options can have [aliases](Reading-Setting-Values#dropdown-option-aliases) that set a variable when selected.

## Dropdown Option Tooltips

You can add an optional tooltip to individual dropdown options by defining `_option_N_desc` localization keys:

```yaml
l_english:
 cmm_example__example_dropdown_option_1_name: "Option A"
 cmm_example__example_dropdown_option_1_desc: "Description for Option A."
 cmm_example__example_dropdown_option_2_name: "Option B"
 cmm_example__example_dropdown_option_2_desc: "Description for Option B."
 cmm_example__example_dropdown_option_3_name: "Option C"
 cmm_example__example_dropdown_option_3_desc: "Description for Option C."
```

The key format is `[Your_Mod_ID]__[Your_Setting_ID]_option_[index]_desc`. If a `_desc` key is not defined for an option, no tooltip is shown for that option.
