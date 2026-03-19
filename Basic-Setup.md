The guide below is based on the CMM Example Mod, which can be found [here on GitHub](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/tree/main/submods/cmf-example-mod), where `cmf-example-mod` is the root mod folder.

You can always use any file name you want, but they must be placed in the correct folder and have the correct file extension.

> **Tip:** If you prefer not to write code by hand, use the [CMM Visual Editor](CMM-Visual-Editor) instead.

## Registration Hook

Follow the [CMF Basic Setup](CMF-Basic-Setup) to create your registration effect and on_action hook. CMM settings are registered inside the same `cmf_on_mod_registration` hook alongside any other CMF features.

## Localization File

Create a **Localization** file for your settings:

- `cmf-example-mod/main_menu/localization/english/cmm_example_mod_l_english.yml`

Optionally, if you need [conditional visibility](Conditional-Visibility) or [settings lists](Settings-List), also create a **Scripted GUI** file:

- `cmf-example-mod/in_game/common/scripted_guis/cmm_example_scripted_gui.txt`

## Next Steps

- [Registering Settings](Registering-Settings) -- all supported setting types
- [Reading Setting Values](Reading-Setting-Values) -- how to access setting values in your mod
- [Localization](Localization) -- localization key reference
