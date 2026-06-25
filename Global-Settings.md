Global settings are shared across all players rather than being country-specific. In multiplayer, only the host can edit global settings. Using the **[CMM Visual Editor](CMM-Visual-Editor)**, toggle the "Global" option to make a setting global.

Every setting type (except text) has a global variant:

- `cmm_register_global_bool_setting`
- `cmm_register_global_button_setting`
- `cmm_register_global_numeric_setting`
- `cmm_register_global_slider_setting`
- `cmm_register_global_dropdown_setting`
- `cmm_register_global_settings_list`

The parameters are identical to their non-global counterparts. See [Reading Setting Values](Reading-Setting-Values#global-settings) for how to access them.

For example, registering a global toggle:

```
cmm_example_register_mod = {
	cmm_register_global_bool_setting = {
		mod_id = cmm_example
		setting_id = global_example_toggle
		tab_id = global
		group_id = global_toggles
		default_value = 0
	}
}
```

Global settings use auto-apply like their non-global counterparts. To react to changes, use `cmf_on_callback`. See [Reacting to Changes](Reading-Setting-Values#reacting-to-changes).

## Global Settings Lists

Global settings lists work the same as regular lists, but their field values are shared across all players. The list itself still requires an `_on_changed` Scripted GUI callback:

```
cmm_example_register_mod = {
	cmm_register_global_settings_list = {
		mod_id = cmm_example
		setting_id = global_example_list
		tab_id = global
		item_count = 5
		is_ordered = 1
	}

	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = global_example_list
		field_id = enabled
		default_value = 1
	}
}
```

The dynamic list API also has global variants:

- `cmm_begin_global_settings_list` / `cmm_add_global_settings_list_item` / `cmm_finish_global_settings_list`
- `cmm_register_global_settings_list_from_list`

These work the same as their non-global counterparts documented on the [Settings List](Settings-List) page.
