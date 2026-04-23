To override a top-level vanilla widget (like `lateralview` or `ingame_topbar`), you have to replace the entire `.gui` file that defines it. That normally forces you to also copy every type and template in that file, even the ones you don't want to change, and keep those copies in sync as the game updates.

CMF includes extracted copies of those definitions from a curated set of vanilla GUI files. Your override only needs the top-level widget itself. This reduces how much you have to maintain and reduces the chance of conflicts with other mods that modify parts of the same vanilla file.

## Covered Files

Extracted definitions are included for these vanilla files:

| Vanilla file | Extracted copy |
|--------------|----------------|
| `foreign_country_lateralview.gui` | `in_game/gui/vanilla/cmf_foreign_country_lateralview_vanilla_types.gui` |
| `government_lateralview.gui` | `in_game/gui/vanilla/cmf_government_lateralview_vanilla_types.gui` |
| `ingame_topbar.gui` | `in_game/gui/vanilla/cmf_ingame_topbar_vanilla_types.gui` |
| `location_window.gui` | `in_game/gui/vanilla/cmf_location_window_vanilla_types.gui` |
| `outliner_entries.gui` | `in_game/gui/vanilla/cmf_outliner_entries_vanilla_types.gui` |
| `single_unit_window.gui` | `in_game/gui/vanilla/cmf_single_unit_window_vanilla_types.gui` |
| `technology_lateralview.gui` | `in_game/gui/vanilla/cmf_technology_lateralview_vanilla_types.gui` |

Only `types` and `template` definitions are extracted. The top-level widget itself is intentionally excluded so your override is the one the game loads.

## Example

Without CMF, overriding `ingame_topbar.gui` required copying the entire vanilla file to preserve everything the widget depends on:

```
@alerts_height = 90
@topbar_height = 40
@panel_bar_height = 90
@left_panel_width = 570
# ... every other vanilla variable ...

template right_panel_maxmin_width { ... }
template lateralview_margins { ... }
# ... every other vanilla template ...

types ingame_topbar_types {
    type topbar_button = button { ... }
    # ... every other vanilla type ...
}

widget = ingame_topbar {
    # your custom top bar
}
```

With CMF, your override only needs the top-level widget if that is all you modify:

```
widget = ingame_topbar {
    # your custom top bar
}
```

## Requesting Coverage for Additional Files

If you need CMF to cover a vanilla file that isn't in the list above, open an issue on the [GitHub repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/issues) or a pull request adding the filename to `VANILLA_FILES` in `tools/cmf_extract_vanilla_types.py`.

## Note:

- GUI constants (`@name = value`) are file-scoped, so your override still needs to declare any variables it references.
