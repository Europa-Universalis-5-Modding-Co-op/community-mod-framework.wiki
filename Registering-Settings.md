All setting types below are registered inside the registration effect you create during [Basic Setup](Basic-Setup). Toggle, dropdown, numeric, and slider settings are auto-applied and do not require a callback. Button settings require a Scripted GUI callback, text settings require a scripted effect callback, and settings lists require a Scripted GUI callback with `cmm_apply_list_change`.

![CMM Example Mod](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Example_Mod.png)

| Setting | Registration Effect | Description |
|---------|-------------------|-------------|
| [Toggle](Toggle) | `cmm_register_bool_setting` | On/off boolean setting |
| [Dropdown](Dropdown) | `cmm_register_dropdown_setting` | Selection from a list of options |
| [Button](Button) | `cmm_register_button_setting` | Action button that triggers an effect |
| [Numeric](Numeric) | `cmm_register_numeric_setting` | Numeric stepper with min/max/step |
| [Slider](Slider) | `cmm_register_slider_setting` | Draggable slider control |
| [Text](Text) | `cmm_register_text_setting` | Free-form text input (singleplayer only) |
| [Settings List](Settings-List) | `cmm_register_settings_list` | Table of items with per-row fields |

All setting types except text also have [global variants](Global-Settings) that are shared across all players and host-editable in multiplayer.
