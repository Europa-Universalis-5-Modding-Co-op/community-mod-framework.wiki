![CMM Ordered Settings List](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Ordered_Settings_List.png)

A settings list allows you to make a table of items where each row has one or more settings (toggles, dropdowns, or numeric steppers). Lists can optionally be ordered, allowing players to rearrange rows.

## Registering a List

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

### How Ordering Works

Each item has a **stable identity number** (1 through `item_count`) that never changes. Field values are stored against this number and always belong to the same item regardless of where it appears on screen.

Reordering only changes a separate **display order list**. When a player moves item 3 to the top, the field variables stay in place -- only the display list is rearranged.

This matters for iteration. `cmm_for_each_list_item` visits items in **display order**, but `$i$` resolves to the **stable item number**. So if the player reorders to [3, 1, 2], your effect runs with `$i$=3` first, then `$i$=1`, then `$i$=2`. The order of iteration reflects the player's chosen priority.

For example, an auto-builder mod could register buildings as an ordered list. The player drags their preferred build order, and `cmm_for_each_list_item` iterates in that order -- the first enabled building encountered is the one to construct.

## Registering List Fields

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

## List Scripted GUI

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

## Attaching Values to List Items

You can attach a game object scope to each item in a settings list. This lets you associate a building type, trade good, or any other game object with a row so you can access it during iteration.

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

	cmm_set_list_item_value = { mod_id = cmm_example setting_id = example_list item = 1 value = building_type:fine_cloth_guild }
	cmm_set_list_item_value = { mod_id = cmm_example setting_id = example_list item = 2 value = building_type:grain_depot }
	cmm_set_list_item_value = { mod_id = cmm_example setting_id = example_list item = 3 value = building_type:silk_workshop }

	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = example_list
		field_id = enabled
		default_value = 1
	}
}
```

The display name in the CMM menu comes from the localization key (`[Your_Mod_ID]__[Your_Setting_ID]_item_[index]_name`) and is independent of the attached value. See [Reading Setting Values](Reading-Setting-Values#list-item-values) for how to access item values during iteration.

## Registering a List from a Game List

When your list items correspond directly to game objects (such as building types, trade goods, etc.) you can build the list dynamically instead of specifying a fixed `item_count`.

### Using cmm_add_settings_list_item

Use `cmm_begin_settings_list` / `cmm_add_settings_list_item` / `cmm_finish_settings_list` to add items one by one. Each call takes a `value` (the game object scope to attach) and a `name` (the localization key for the row label).

```
cmm_example_register_mod = {
	cmm_begin_settings_list = {
		mod_id = cmm_example
		setting_id = building_list
		tab_id = buildings
		is_ordered = 0
	}

	# name = localization key for the row label, value = attached game object scope
	cmm_add_settings_list_item = { mod_id = cmm_example setting_id = building_list value = building_type:fine_cloth_guild name = fine_cloth_guild }
	cmm_add_settings_list_item = { mod_id = cmm_example setting_id = building_list value = building_type:grain_depot name = grain_depot }
	cmm_add_settings_list_item = { mod_id = cmm_example setting_id = building_list value = building_type:silk_workshop name = silk_workshop }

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

### Using cmm_register_settings_list_from_list

Alternatively, use `cmm_register_settings_list_from_list` to build a settings list directly from an existing country variable list. Each entry in the source list becomes one row, and its scope is automatically stored as the item value:

```
cmm_example_register_mod = {
	# Assumes my_buildings_list is a country variable list of building_type scopes
	cmm_register_settings_list_from_list = {
		mod_id = cmm_example
		setting_id = building_list
		tab_id = buildings
		is_ordered = 0
		list = my_buildings_list
	}

	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = building_list
		field_id = enabled
		default_value = 1
	}
}
```

Row labels use the `[Mod_ID]__[Setting_ID]_item_[N]_name` localization key pattern.

### Key rules for the dynamic API

- Items are auto-numbered starting from 1 in the order they are added.
- Maximum 20 items (same limit as the static API). Items beyond 20 are silently ignored.
- `cmm_finish_settings_list` must be called before any field registration (`cmm_register_list_bool_field`, etc.). Not needed when using `cmm_register_settings_list_from_list`.
- The entire block runs on every registration cycle, but is idempotent -- items are only added on the first run.
- The Scripted GUI callback and localization for the list name, column header (`_item_column_name`), and field headers follow the same patterns as a static list.
- When using `cmm_add_settings_list_item`, the `name` parameter sets the localization key for each row label. When using `cmm_register_settings_list_from_list`, row labels require `_item_N_name` localization keys.

## Global Settings Lists

Settings lists also have global variants, registered with `cmm_register_global_settings_list`, `cmm_begin_global_settings_list`, and `cmm_register_global_settings_list_from_list`. These work identically to their non-global counterparts, but field values are stored in global variable maps instead of country variable maps. In multiplayer, only the host can edit global lists.

```
cmm_example_register_mod = {
	cmm_register_global_settings_list = {
		mod_id = cmm_example
		setting_id = global_example_list
		tab_id = global
		item_count = 3
		is_ordered = 1
	}

	cmm_register_list_bool_field = {
		mod_id = cmm_example
		setting_id = global_example_list
		field_id = enabled
		default_value = 1
	}
}
```

The Scripted GUI callback follows the same pattern:

```
cmm_example__global_example_list_on_changed = {
	scope = country

	effect = {
		cmm_apply_list_change = {
			setting = cmm_example__global_example_list
		}
	}
}
```
