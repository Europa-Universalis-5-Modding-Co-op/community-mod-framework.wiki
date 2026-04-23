To override a top-level vanilla widget (like `lateralview` or `ingame_topbar`), you have to replace the entire `.gui` file that defines it. Replacing the file also wipes out any shared type, template, and variable definitions that live alongside the widget, breaking any other widget that references them.

CMF includes extracted copies of the type, template, and variable definitions from a curated set of vanilla GUI files. The copies live outside the original file, so you can replace the file to override the top-level widget and the shared definitions will still load.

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

Only `types`, `template`, and top-level `@variable` definitions are extracted. The top-level widget itself is intentionally excluded so your override is the one the game loads.

## Use

There is nothing to register or call. If your mod depends on CMF and you override one of the listed vanilla files, the types, templates, and variables from the original file remain available through the extracted copy.

For example, if you fully replace `ingame_topbar.gui` to customize the top bar, you still have access to `@topbar_height`, `@panel_bar_height`, `@left_panel_width`, and similar definitions, because CMF includes them in `cmf_ingame_topbar_vanilla_types.gui`.

## Overriding an Extracted Definition

If you want to change one of the extracted types, templates, or variables, define your own version in any mod GUI file. Because your mod loads after CMF (via the dependency), your definition takes precedence over CMF's extracted one.

## Requesting Coverage for Additional Files

If you need CMF to cover a vanilla file that isn't in the list above, open an issue on the [GitHub repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/issues) or a pull request adding the filename to `VANILLA_FILES` in `tools/cmf_extract_vanilla_types.py`.
