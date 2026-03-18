All setting types below are registered inside the registration effect you create during [Basic Setup](Basic-Setup). Most settings work automatically — just register them and CMM handles the UI and value storage.

Only [Text](Text) and [Settings List](Settings-List) require callbacks. All other types use auto-apply and work out of the box.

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

All setting types except text have [global variants](Global-Settings) that are shared across all players and host-editable in multiplayer.
