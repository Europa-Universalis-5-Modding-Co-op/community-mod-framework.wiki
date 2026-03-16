# Toggle

![CMM Toggle](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Toggle.png)

You can create a toggle using `cmm_register_bool_setting`, placed inside your registration effect:

```
cmm_example_register_mod = {
	cmm_register_bool_setting = {
		mod_id = cmm_example        # Your mod ID
		setting_id = example_toggle # Your setting ID
		tab_id = general            # Your tab ID
		group_id = general_toggles  # Your group ID
		default_value = 0           # 0 = Disabled, 1 = Enabled
	}
}
```

Then inside your Scripted GUI file add:

```
cmm_example__example_toggle_on_changed = {
	scope = country

	effect = {
		cmm_toggle_bool_setting = {
			setting = cmm_example__example_toggle
		}
		# optional custom effects
	}
}
```

- `cmm_example__example_toggle_on_changed` -- runs whenever the toggle is clicked. Must be named `[Your_Mod_ID]__[Your_Setting_ID]_on_changed`.
- `cmm_toggle_bool_setting` -- a CMM-provided helper that handles the setting change.
- `setting` -- must be `[Your_Mod_ID]__[Your_Setting_ID]`.

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]` (1 = enabled, 0 = disabled).

Elsewhere in your mod you can access the value through `var:[Your_Mod_ID]__[Your_Setting_ID]`:

```
your_effect = {
	if = {
		limit = {
			var:cmm_example__example_toggle = 1
		}
		# Your effect logic here
	}
}
```

The above would only run if the toggle is enabled.
