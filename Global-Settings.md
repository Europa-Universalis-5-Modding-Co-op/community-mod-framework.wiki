# Global Settings

Global settings are stored in global variables instead of country variables, making them shared across all players. In multiplayer, only the host can edit global settings.

Every basic setting type (except text) has a global variant:

- `cmm_register_global_bool_setting`
- `cmm_register_global_button_setting`
- `cmm_register_global_numeric_setting`
- `cmm_register_global_slider_setting`
- `cmm_register_global_dropdown_setting`

The parameters and Scripted GUI callbacks are identical to their non-global counterparts. The only difference is that the value is stored in a **global** variable instead of a country variable. Access it with `global_var:[Your_Mod_ID]__[Your_Setting_ID]` instead of `var:`.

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

With the same Scripted GUI pattern:

```
cmm_example__global_example_toggle_on_changed = {
	scope = country

	effect = {
		cmm_toggle_bool_setting = {
			setting = cmm_example__global_example_toggle
		}
	}
}
```

To read the value elsewhere in your mod, use `global_var:`:

```
your_effect = {
	if = {
		limit = {
			global_var:cmm_example__global_example_toggle = 1
		}
		# Your effect logic here
	}
}
```
