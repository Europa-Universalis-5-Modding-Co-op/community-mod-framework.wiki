![CMM Button](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Button.png)

You can create an action button using `cmm_register_button_setting`:

```
cmm_example_register_mod = {
	cmm_register_button_setting = {
		mod_id = cmm_example
		setting_id = example_button
		tab_id = general
		group_id = general_toggles
	}
}
```

Buttons have no stored value. To run an effect when the button is clicked, hook into `cmm_on_setting_changed` — see [Reacting to Changes](Reading-Setting-Values#reacting-to-changes).
