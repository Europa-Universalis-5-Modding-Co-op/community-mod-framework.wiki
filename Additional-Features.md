# Additional Features

## The is_host Trigger

CMM provides an easy-to-use trigger to check if the current country is controlled by the host player.

```
if = {
	limit = {
		is_host = yes
	}
	# This will run if the country is controlled by the host
}
```

This will always evaluate to yes in a singleplayer game.

## Conditional Visibility

Any setting Scripted GUI callback can include an optional `is_shown` block to conditionally hide the setting row:

```
cmm_example__example_toggle_on_changed = {
	scope = country

	is_shown = {
		# Only show this setting if another setting is enabled
		var:cmm_example__some_other_setting = 1
	}

	effect = {
		cmm_toggle_bool_setting = {
			setting = cmm_example__example_toggle
		}
	}
}
```

This works for all setting types that use Scripted GUI callbacks (everything except text settings).
