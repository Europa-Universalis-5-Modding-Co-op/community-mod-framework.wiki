The Community Mod Menu (CMM) is a shared in-game settings UI that allows multiple mods to hook into a single menu through a registration API. It supports toggles, sliders, dropdowns, buttons, text inputs, and settings lists.

![CMM Example Mod](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Example_Mod.png)

## Get Started

The easiest way to create CMM settings is with the **[CMM Visual Editor](CMM-Visual-Editor)**, a browser-based tool that generates all required files (effects, scripted GUIs, localization, on_action) with no manual scripting. It supports every setting type, live preview, and can import existing mods.

To set up manually instead, see [CMM Basic Setup](CMM-Basic-Setup).

## Without a Country

The menu opens with no country selected, on the country selection lobby and in observer mode. It shows every registered setting, with the values from the last country held, and the mod action log can be opened. Settings cannot be changed until you have a country.

This is unavailable in saves created before it was added to CMF.
