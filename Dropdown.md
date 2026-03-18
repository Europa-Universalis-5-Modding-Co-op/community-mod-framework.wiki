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

That's it — the dropdown works automatically.

Individual dropdown options can have [aliases](Reading-Setting-Values#dropdown-option-aliases) that set a variable when selected, and optional [description tooltips](Localization#dropdown-option-descriptions).

To run custom logic when the selection changes, see [Reacting to Changes](Reading-Setting-Values#reacting-to-changes).
