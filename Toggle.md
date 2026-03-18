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

That's it — the toggle works automatically. When the player clicks it, the value is toggled between 0 and 1.

To run custom logic when the toggle changes, see [Reacting to Changes](Reading-Setting-Values#reacting-to-changes).
