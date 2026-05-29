CMM provides a visual editor tool that lets you create and manage settings without writing any code by hand. It generates all the required files (effects, scripted GUIs, localization, on_action, and metadata) from a browser-based interface.

![CMM Visual Editor](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Visual_Editor.png)

## Requirements:

1. [Python](https://www.python.org/downloads/)
2. [Git](https://git-scm.com/install/windows)

## Running

Run the following in a terminal to download and launch the tool:

```powershell
curl.exe -sL https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/tools/cmm-visual-editor.bat -o "$env:TEMP\cmm-visual-editor.bat"; & "$env:TEMP\cmm-visual-editor.bat"
```

This will launch the tool in your browser. It will install any dependencies if needed and will not leave any files behind after use.

## Local Install

To download the persistent launcher, run the following in the directory you want to place it:

```powershell
curl.exe -sL https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/tools/cmm-visual-editor.bat -o cmm-visual-editor.bat
```

Double-click/run the downloaded `cmm-visual-editor.bat` to launch. The local launcher automatically checks for updates on each launch.

The launcher is also available for download on the [releases page](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/releases).

## Features

- **Visual editor**: Create and modify any setting type (toggle, button, numeric, slider, dropdown, text, settings list) with tabs, groups, and localization.
- **Live preview**: See how your settings will look in the CMM menu as you edit.
- **Code preview**: View the generated Paradox script files in real time.
- **Import existing mods**: Load an existing mod directory to edit its CMM settings.
- **Direct save**: Save changes directly back to your mod files, or download as a ZIP.

## Generated Files

The tool writes the following five files into your mod directory, where `<prefix>` is the file prefix you choose (defaults to your mod ID).

- `in_game/common/on_action/<prefix>_cmm_on_action.txt` — hooks your mod into `cmf_on_mod_registration`.
- `in_game/common/scripted_effects/<prefix>_cmm_effects.txt` — all `cmm_register_*` calls and text setting callbacks.
- `in_game/common/scripted_guis/<prefix>_cmm_scripted_gui.txt` — `_on_changed` scripted GUI callbacks for each setting.
- `main_menu/localization/english/<prefix>_cmm_l_english.yml` — all localization keys.
- `.metadata/metadata.json` — mod metadata with CMM listed as a dependency.

These are the only files the tool reads and writes. Any other files in your mod directory are left untouched.

## Editing Existing Mods

When you open an existing mod directory, the tool scans for the files listed above and loads their settings into the editor. You can then modify anything and save the changes back.

Custom logic you add to your scripted GUI callbacks or text effect callbacks is preserved when re-saving from the tool.
