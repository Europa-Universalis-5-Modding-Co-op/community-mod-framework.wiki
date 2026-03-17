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

### Dropdown Option Aliases

You can assign an alias to individual [dropdown](Dropdown) options. When that option is selected, a variable with the alias name is set. When a different option is selected, the alias variable is removed. This lets you check which option is active with `has_variable`.

Add `cmm_sync_dropdown_option_alias` in two places, one call per aliased option. Not all options need an alias -- option 1 in this example has none.

```
# In your registration effect:
your_mod_register = {
	cmm_register_dropdown_setting = {
		mod_id = your_mod
		setting_id = your_dropdown
		tab_id = general
		group_id = general_values
		default_index = 1
		option_count = 3
	}
	cmm_sync_dropdown_option_alias = {
		setting = your_mod__your_dropdown
		index = 2
		alias = using_feature_b
	}
	cmm_sync_dropdown_option_alias = {
		setting = your_mod__your_dropdown
		index = 3
		alias = using_feature_c
	}
}
```

```
# In your _on_changed Scripted GUI callback:
your_mod__your_dropdown_on_changed = {
	scope = country
	effect = {
		cmm_apply_dropdown_change = {
			setting = your_mod__your_dropdown
		}
		cmm_sync_dropdown_option_alias = {
			setting = your_mod__your_dropdown
			index = 2
			alias = using_feature_b
		}
		cmm_sync_dropdown_option_alias = {
			setting = your_mod__your_dropdown
			index = 3
			alias = using_feature_c
		}
	}
}
```

Then check the active option anywhere:

```
if = {
	limit = { has_variable = using_feature_b }
	# Option 2 is selected
}
```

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
- `$i$` -- the stable item number (1 through `item_count`), not the display position. Items are visited in display order, so for an ordered list where the player has reordered to [3, 1, 2], your effect runs with `$i$=3` first, then `$i$=1`, then `$i$=2`.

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
