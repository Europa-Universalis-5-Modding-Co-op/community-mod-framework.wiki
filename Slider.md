![CMM Slider](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Slider.png)

You can create a slider using `cmm_register_slider_setting`:

```
cmm_example_register_mod = {
	cmm_register_slider_setting = {
		mod_id = cmm_example
		setting_id = example_slider
		tab_id = general
		group_id = general_values
		default_value = 50
		min_value = 0
		max_value = 100
		step_value = 1
	}
}
```

The parameters are the same as [numeric](Numeric) settings. Players can click on the track to jump to a position, double click to drag, or use the `-` / `+` buttons on either side.

That's all that's needed -- CMM auto-applies the value when the player changes it.

### Optional Callback

If you need custom side effects when the slider changes (e.g. syncing an alias or controlling [conditional visibility](Conditional-Visibility)), define a `_on_changed` Scripted GUI:

```
cmm_example__example_slider_on_changed = {
	scope = country

	effect = {
		# Your custom side effects here
	}
}
```

You do **not** need to call any CMM helper inside the effect -- the value is already applied before your callback runs.
