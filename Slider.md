# Slider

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

Then add the Scripted GUI callback:

```
cmm_example__example_slider_on_changed = {
	scope = country

	effect = {
		cmm_apply_slider_change = {
			setting = cmm_example__example_slider
		}
		# optional custom logic
	}
}
```

- `cmm_apply_slider_change` -- a CMM-provided helper that handles the slider value change.

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]`.
