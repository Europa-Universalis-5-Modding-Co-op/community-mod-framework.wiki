Global settings are stored in global variable maps instead of country variable maps, making them shared across all players. In multiplayer, only the host can edit global settings.

Every basic setting type (except text) has a global variant:

- `cmm_register_global_bool_setting`
- `cmm_register_global_button_setting`
- `cmm_register_global_numeric_setting`
- `cmm_register_global_slider_setting`
- `cmm_register_global_dropdown_setting`

The parameters are identical to their non-global counterparts. Bool, dropdown, numeric, and slider global settings are auto-applied -- no `_on_changed` callback is required unless you need custom side effects. Button settings still require a callback. See [Reading Setting Values](Reading-Setting-Values#global-settings) for how to access them.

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

Settings lists also have global variants. See [Settings List -- Global Settings Lists](Settings-List#global-settings-lists) for the full API:

- `cmm_register_global_settings_list`
- `cmm_begin_global_settings_list`
- `cmm_register_global_settings_list_from_list`
