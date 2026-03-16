# Button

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

Then add the Scripted GUI callback:

```
cmm_example__example_button_on_changed = {
	scope = country

	effect = {
		# The effect to take place once your button is pressed
	}
}
```
