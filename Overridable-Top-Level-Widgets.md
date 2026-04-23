Top-level vanilla widgets (like `lateralview` or `ingame_topbar`) can only be replaced by overriding the entire `.gui` file that defines them. That override also wipes out any shared type, template, and variable definitions that happen to live in the same file, breaking any other widget that references them.

CMF includes extracted copies of the type, template, and variable definitions from a curated set of vanilla GUI files. The copies live outside the original file, so they remain loaded when a dependent mod overrides the top-level widget.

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

There is nothing to register or call. If your mod depends on CMF and overrides one of the listed vanilla files, any types, templates, and variables from the original file remain available through the extracted copy.

For example, a mod that fully replaces `ingame_topbar.gui` still has access to `@topbar_height`, `@panel_bar_height`, `@left_panel_width`, and similar definitions, because CMF includes them in `cmf_ingame_topbar_vanilla_types.gui`.

## Overriding an Extracted Type or Template

If your mod needs to redefine a specific `type` or `template` that is also present in an extracted file, define your override as normal in any mod GUI file. The extractor detects mod-level redefinitions and omits them from the extracted output, so no duplicate-definition conflict occurs.

This detection runs when CMF regenerates the extracted files, which happens at CMF development time. If you are contributing to CMF and add a redefinition that collides with an extracted type, run the extractor to refresh the outputs:

```
python tools/cmf_extract_vanilla_types.py
```

## Requesting Coverage for Additional Files

If you need CMF to cover a vanilla file that isn't in the list above, open an issue on the [GitHub repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/issues) or a pull request adding the filename to `VANILLA_FILES` in `tools/cmf_extract_vanilla_types.py`.
