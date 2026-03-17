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

That's all that's needed -- the toggle is fully functional. CMM auto-applies the value when the player clicks it.

### Optional Callback

If you need custom side effects when the toggle changes (e.g. running additional logic, syncing an alias, or controlling [conditional visibility](Conditional-Visibility)), define a `_on_changed` Scripted GUI:

```
cmm_example__example_toggle_on_changed = {
	scope = country

	effect = {
		# Your custom side effects here
	}
}
```

- `cmm_example__example_toggle_on_changed` -- must be named `[Your_Mod_ID]__[Your_Setting_ID]_on_changed`.
- You do **not** need to call any CMM helper inside the effect -- the value is already applied before your callback runs.
