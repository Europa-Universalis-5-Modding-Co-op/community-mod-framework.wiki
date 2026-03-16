# Basic Settings

All setting types below are registered inside the registration effect you created during [Manual Setup](CMM-Manual-Setup). Each setting requires a **Scripted GUI callback** in your scripted GUI file.

![CMM Example Mod](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Example_Mod.png)

## Toggle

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

- `cmm_example__example_toggle_on_changed` — runs whenever the toggle is clicked. Must be named `[Your_Mod_ID]__[Your_Setting_ID]_on_changed`.
- `cmm_toggle_bool_setting` — a CMM-provided helper that handles the setting change.
- `setting` — must be `[Your_Mod_ID]__[Your_Setting_ID]`.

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

## Dropdown

![CMM Dropdown](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Dropdown.png)

You can create a dropdown using `cmm_register_dropdown_setting`:

```
cmm_example_register_mod = {
	cmm_register_dropdown_setting = {
		mod_id = cmm_example
		setting_id = example_dropdown
		tab_id = general
		group_id = general_values
		default_index = 1  # The default selected option (starting from 1)
		option_count = 3   # The total number of options
	}
}
```

Then add the Scripted GUI callback:

```
cmm_example__example_dropdown_on_changed = {
	scope = country

	effect = {
		cmm_apply_dropdown_change = {
			setting = cmm_example__example_dropdown
		}
	}
}
```

- `cmm_apply_dropdown_change` — a CMM-provided helper that handles selection.

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]`, storing the selected option ordinal (starting from 1).

```
if = {
	limit = {
		var:cmm_example__example_dropdown = 1
	}
	# This will run if the dropdown has the first option selected.
}
```

## Button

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

## Numeric

![CMM Numeric](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Numeric.png)

You can create a numeric stepper using `cmm_register_numeric_setting`:

```
cmm_example_register_mod = {
	cmm_register_numeric_setting = {
		mod_id = cmm_example
		setting_id = example_numeric
		tab_id = general
		group_id = general_values
		default_value = 5 # Starting value
		min_value = 0     # Minimum value
		max_value = 10    # Maximum value
		step_value = 1    # Step size
	}
}
```

- `default_value` — the initial value.
- `min_value` / `max_value` — the allowed range.
- `step_value` — how much the value changes per click. Ctrl+click changes by 5x the step, and shift+click jumps to min or max.

Then add the Scripted GUI callback:

```
cmm_example__example_numeric_on_changed = {
	scope = country

	effect = {
		cmm_apply_numeric_change = {
			setting = cmm_example__example_numeric
		}
		# optional custom logic
	}
}
```

- `cmm_apply_numeric_change` — a CMM-provided helper that handles the value change based on the click modifier.

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]`.

```
if = {
	limit = {
		var:cmm_example__example_numeric > 5
	}
	# This will run if the value is greater than 5.
}
```

## Slider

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

The parameters are the same as numeric settings. Players can click on the track to jump to a position, double click to drag, or use the `-` / `+` buttons on either side.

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

- `cmm_apply_slider_change` — a CMM-provided helper that handles the slider value change.

The value is synced with a country variable named `[Your_Mod_ID]__[Your_Setting_ID]`.

## Text

![CMM Text](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Text.png)

> **Note:** Text settings are **singleplayer only**.

You can create a text input using `cmm_register_text_setting`:

```
cmm_example_register_mod = {
	cmm_register_text_setting = {
		mod_id = cmm_example
		setting_id = example_text
		tab_id = general
		group_id = general_values
		character_limit = 42  # Maximum number of characters allowed
		quote_text = 1        # 1 = wrap submitted text in double quotes, 0 = do not wrap
	}
}
```

- `character_limit` — the maximum number of characters the player can enter. Must be at least 1.
- `quote_text` — when set to 1, CMM wraps the submitted text in double quotes before passing it to your effect. This is needed for use in some cases, such as `change_country_name = $text$`.

Text settings use a **scripted effect** callback instead of a Scripted GUI. Create an effect that will run when text is submitted:

```
cmm_example__example_text_on_changed = {
	# This effect receives the submitted text as $text$.
	# In this example it changes the country name to whatever the player typed.
	change_country_name = $text$
}
```

- The callback must be named `[Your_Mod_ID]__[Your_Setting_ID]_on_changed`.
- The submitted text is available as `$text$`.
