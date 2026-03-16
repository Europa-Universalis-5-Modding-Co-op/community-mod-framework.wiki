# Advanced Settings

## Settings List

![CMM Ordered Settings List](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Ordered_Settings_List.png)

A settings list allows you to make a table of items where each row has one or more settings (toggles, dropdowns, or numeric steppers). Lists can optionally be ordered, allowing players to rearrange rows.

### Registering a List

First, register the list itself using `cmm_register_settings_list`:

```
cmm_example_register_mod = {
	cmm_register_settings_list = {
		mod_id = cmm_example
		setting_id = example_list
		tab_id = general
		item_count = 5    # Number of rows
		is_ordered = 1    # 1 = players can reorder rows, 0 = fixed order
	}
}
```

- `item_count` -- the number of rows in the list, between 1 and 20.
- `is_ordered` -- when set to 1, players can reorder rows by clicking the arrow buttons. Click moves one position; shift+click moves to the top or bottom.

### Registering List Fields

After registering the list, register one or more fields. Each field becomes a column in the list:

**Bool field** (toggle column):

```
	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = example_list
		field_id = enabled
		default_value = 1
	}
```

**Dropdown field** (dropdown column):

```
	cmm_register_list_dropdown_field = {
		mod_id = cmm_example
		setting_id = example_list
		field_id = mode
		default_index = 1
		option_count = 3
	}
```

**Numeric field** (numeric stepper column):

```
	cmm_register_list_numeric_field = {
		mod_id = cmm_example
		setting_id = example_list
		field_id = weight
		default_value = 5
		min_value = 0
		max_value = 10
		step_value = 1
	}
```

### List Scripted GUI

Add the Scripted GUI callback for the list:

```
cmm_example__example_list_on_changed = {
	scope = country

	effect = {
		cmm_apply_list_change = {
			setting = cmm_example__example_list
		}
		# optional custom logic
	}
}
```

- `cmm_apply_list_change` -- a CMM-provided helper that handles all list interactions (reordering, toggling, dropdown cycling, and numeric changes).

### Reading List Field Values

Each field value is stored in a country variable following this pattern:

```
var:[Your_Mod_ID]__[Your_Setting_ID]_item_[item_number]_field_[field_slot]
```

- `item_number` -- the item number (1 through `item_count`).
- `field_slot` -- the field registration order (1 through 5). The first field you register gets slot 1, the second gets slot 2, and so on.

For example, with the list registered above, the "enabled" bool field (slot 1) for item 3 would be:

```
var:cmm_example__example_list_item_3_field_1
```

### Iterating List Items

CMM provides `cmm_for_each_list_item` to iterate over all items in a list. It resolves each item identity and calls your effect with `$i$` set to the item number, so you can use it directly in variable names.

```
# Call this to iterate:
cmm_for_each_list_item = {
	setting = cmm_example__example_list
	effect = cmm_example__example_list_each_item
}

# Your effect, called once per item:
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

- `cmm_for_each_list_item` -- iterates the list in its current order (respecting any reordering the player has done).
- `setting` -- the composite setting key (`[Your_Mod_ID]__[Your_Setting_ID]`).
- `effect` -- the name of your scripted effect to call for each item.
- `$i$` -- automatically substituted with the item number, allowing you to construct variable names like `var:cmm_example__example_list_item_$i$_field_1`.

### Attaching Values to List Items

You can attach an arbitrary flag value to each item in a settings list. This lets you associate a game object key (such as a building type, good, or any other identifier) with a row so you can branch on it during iteration.

Call `cmm_set_list_item_value` inside your registration effect, after `cmm_register_settings_list`:

```
cmm_example_register_mod = {
	cmm_register_settings_list = {
		mod_id = cmm_example
		setting_id = example_list
		tab_id = general
		item_count = 3
		is_ordered = 0
	}

	cmm_set_list_item_value = { mod_id = cmm_example setting_id = example_list item = 1 value = fine_cloth_guild }
	cmm_set_list_item_value = { mod_id = cmm_example setting_id = example_list item = 2 value = grain_depot }
	cmm_set_list_item_value = { mod_id = cmm_example setting_id = example_list item = 3 value = silk_workshop }

	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = example_list
		field_id = enabled
		default_value = 1
	}
}
```

During iteration, read the value with `var:$setting$_item_$i$_value` and compare it against the expected flag:

```
cmm_example__example_list_each_item = {
	# $setting$ = cmm_example__example_list, $i$ = item number
	if = {
		limit = {
			AND = {
				var:$setting$_item_$i$_field_1 = 1  # enabled
				var:$setting$_item_$i$_value = flag:fine_cloth_guild
			}
		}
		# This item is enabled and refers to the fine_cloth_guild building
	}
}
```

The display name in the CMM menu comes from the localization key (`[Your_Mod_ID]__[Your_Setting_ID]_item_[index]_name`) and is independent of the attached value.

### Registering a List from a Game List

When your list items correspond directly to game objects (such as building types, trade goods, etc.) you can build the list dynamically using `cmm_begin_settings_list` / `cmm_add_settings_list_item` / `cmm_finish_settings_list` instead of specifying a fixed `item_count`.

Each added row label is the localization key of its `value`, so no separate `_item_N_name` localization keys are required. The value is also readable during iteration as `var:$setting$_item_$i$_value`.

```
cmm_example_register_mod = {
	cmm_begin_settings_list = {
		mod_id = cmm_example
		setting_id = building_list
		tab_id = buildings
		is_ordered = 0
	}

	# Add items one by one
	cmm_add_settings_list_item = { mod_id = cmm_example setting_id = building_list value = fine_cloth_guild }
	cmm_add_settings_list_item = { mod_id = cmm_example setting_id = building_list value = grain_depot }
	cmm_add_settings_list_item = { mod_id = cmm_example setting_id = building_list value = silk_workshop }

	# Must call this before registering fields
	cmm_finish_settings_list = { mod_id = cmm_example setting_id = building_list }

	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = building_list
		field_id = enabled
		default_value = 1
	}
}
```

Then iterate with `cmm_for_each_list_item` and read each value:

```
cmm_for_each_list_item = {
	setting = cmm_example__building_list
	effect = cmm_example__building_list_each_item
}

cmm_example__building_list_each_item = {
	if = {
		limit = {
			AND = {
				var:$setting$_item_$i$_field_1 = 1  # enabled
				var:$setting$_item_$i$_value = flag:fine_cloth_guild
			}
		}
		# This item is the fine_cloth_guild building and is enabled
	}
}
```

**Key rules for the dynamic API:**

- Items are auto-numbered starting from 1 in the order you call `cmm_add_settings_list_item`.
- Maximum 20 items (same limit as the static API). Items beyond 20 are silently ignored.
- `cmm_finish_settings_list` must be called before any field registration (`cmm_register_list_bool_field`, etc.).
- The entire begin/add/finish block runs on every registration cycle, but is idempotent -- items are only added on the first run.
- The Scripted GUI callback and localization for the list name, column header (`_item_column_name`), and field headers follow the same patterns as a static list. Row label localization (`_item_N_name` keys) is not needed since the row label comes from each value key.

---

## Global Settings

Global settings are stored in global variables instead of country variables, making them shared across all players. In multiplayer, only the host can edit global settings.

Every basic setting type (except text) has a global variant:

- `cmm_register_global_bool_setting`
- `cmm_register_global_button_setting`
- `cmm_register_global_numeric_setting`
- `cmm_register_global_slider_setting`
- `cmm_register_global_dropdown_setting`

The parameters and Scripted GUI callbacks are identical to their non-global counterparts. The only difference is that the value is stored in a **global** variable instead of a country variable. Access it with `global_var:[Your_Mod_ID]__[Your_Setting_ID]` instead of `var:`.

For example, registering a global toggle:

```
cmm_example_register_mod = {
	cmm_register_global_bool_setting = {
		mod_id = cmm_example
		setting_id = global_example_toggle
		tab_id = global
		group_id = global_toggles
		default_value = 0
	}
}
```

With the same Scripted GUI pattern:

```
cmm_example__global_example_toggle_on_changed = {
	scope = country

	effect = {
		cmm_toggle_bool_setting = {
			setting = cmm_example__global_example_toggle
		}
	}
}
```

To read the value elsewhere in your mod, use `global_var:`:

```
your_effect = {
	if = {
		limit = {
			global_var:cmm_example__global_example_toggle = 1
		}
		# Your effect logic here
	}
}
```
