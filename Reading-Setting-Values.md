Setting values are stored as variables that you can read anywhere in your mod's scripted effects or triggers.

## Basic Settings

Toggle, dropdown, numeric, and slider settings store their value in a **country variable** named `[Your_Mod_ID]__[Your_Setting_ID]`.

Access it with `var:`:

```
if = {
	limit = {
		var:cmm_example__example_toggle = 1
	}
	# Runs if the toggle is enabled
}
```

| Setting | Value |
|---------|-------|
| Toggle | `0` = disabled, `1` = enabled |
| Dropdown | Selected option ordinal (starting from 1) |
| Numeric | The current numeric value |
| Slider | The current slider value |
| Button | No stored value (fires an effect on click) |
| Text | No stored value (submitted text is passed as `$text$` to the callback) |

## Global Settings

[Global settings](Global-Settings) store their value in a **global variable** instead of a country variable. Access it with `global_var:`:

```
if = {
	limit = {
		global_var:cmm_example__global_example_toggle = 1
	}
	# Runs if the global toggle is enabled
}
```

## Settings List Fields

Each field in a [settings list](Settings-List) is stored in a country variable following this pattern:

```
var:[Your_Mod_ID]__[Your_Setting_ID]_item_[item_number]_field_[field_slot]
```

- `item_number` -- the item number (1 through `item_count`).
- `field_slot` -- the field registration order (1 through 5). The first field you register gets slot 1, the second gets slot 2, and so on.

For example, the "enabled" bool field (slot 1) for item 3:

```
var:cmm_example__example_list_item_3_field_1
```

## Setting Aliases

You can give a setting an **alias** -- a second variable that mirrors the main setting value. This lets you use a shorter or more meaningful name in your scripts while keeping the CMM internal name intact.

Aliases are:
- **Synced on menu open** -- every time CMM registration runs, the alias is set to the main variable's current value.
- **Synced on change** -- when the player changes the setting through the CMM UI, the alias is immediately updated.
- **One-way** -- changing the alias variable directly (e.g. `change_variable`) does **not** update the main setting.

### Manual Setup

Add `cmm_sync_setting_alias` in two places -- your registration effect (syncs on menu open) and your `_on_changed` callback (syncs immediately on UI change):

```
# In your registration effect:
your_mod_register = {
	cmm_register_bool_setting = {
		mod_id = your_mod
		setting_id = my_toggle
		tab_id = general
		group_id = settings
		default_value = 1
	}
	cmm_sync_setting_alias = {
		setting = your_mod__my_toggle
		alias = your_mod_toggle
	}
}
```

```
# In your _on_changed callback:
your_mod__my_toggle_on_changed = {
	scope = country
	effect = {
		cmm_toggle_bool_setting = {
			setting = your_mod__my_toggle
		}
		cmm_sync_setting_alias = {
			setting = your_mod__my_toggle
			alias = your_mod_toggle
		}
	}
}
```

Now `var:your_mod_toggle` mirrors `var:your_mod__my_toggle`.

For list fields, use `cmm_sync_list_field_alias` with a concrete item number for each item:

```
cmm_sync_list_field_alias = {
	field = your_mod__your_list_item_1_field_1
	alias = your_mod_enabled_1
}
```

### Using the Visual Editor

The [Visual Editor](CMM-Visual-Editor) shows a pencil button next to each accessor field. Click it to customize the variable name. If you change it from the default, the editor generates alias sync code automatically.

## Iterating List Items

CMM provides `cmm_for_each_list_item` to iterate over all items in a list. It calls your effect with `$i$` set to each item number in the current order (respecting any reordering the player has done).

```
cmm_for_each_list_item = {
	setting = cmm_example__example_list
	effect = cmm_example__example_list_each_item
}

cmm_example__example_list_each_item = {
	# $i$ is the resolved item number (1-5)
	if = {
		limit = {
			var:cmm_example__example_list_item_$i$_field_1 = 1  # "enabled" field is on
		}
		# Do something with this item
		# var:cmm_example__example_list_item_$i$_field_2  (mode, dropdown)
		# var:cmm_example__example_list_item_$i$_field_3  (weight, numeric)
	}
}
```

- `setting` -- the composite setting key (`[Your_Mod_ID]__[Your_Setting_ID]`).
- `effect` -- the name of your scripted effect to call for each item.
- `$i$` -- automatically substituted with the item number.

## List Item Values

If you attached values to list items (via `cmm_set_list_item_value`, `cmm_add_settings_list_item`, or `cmm_register_settings_list_from_list`), the attached game object scope is available during iteration as `scope:cmm_list_current_item_value`:

```
cmm_example__example_list_each_item = {
	# scope:cmm_list_current_item_value = the attached game object scope
	if = {
		limit = {
			AND = {
				var:$setting$_item_$i$_field_1 = 1  # enabled
				scope:cmm_list_current_item_value = building_type:fine_cloth_guild
			}
		}
		# This item is enabled and refers to the fine_cloth_guild building
	}
}
```
