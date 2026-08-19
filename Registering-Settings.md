All setting types below are registered inside the registration effect you create during [CMM Basic Setup](CMM-Basic-Setup). Most settings work automatically: just register them and CMM handles the UI and value storage.

> **Tip:** The **[CMM Visual Editor](CMM-Visual-Editor)** can generate all of these registrations (plus localization and callbacks) from a browser-based interface.

![CMM Example Mod](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Example_Mod.png)

| Setting | Registration Effect | Description |
|---------|-------------------|-------------|
| [Toggle](Toggle) | `cmm_register_bool_setting` | On/off boolean setting |
| [Dropdown](Dropdown) | `cmm_register_dropdown_setting` | Selection from a list of options |
| [Button](Button) | `cmm_register_button_setting` | Action button that triggers an effect |
| [Numeric](Numeric) | `cmm_register_numeric_setting` | Numeric stepper with min/max/step |
| [Slider](Slider) | `cmm_register_slider_setting` | Draggable slider control |

All setting types except text have [global variants](Global-Settings) that are shared across all players and host-editable in multiplayer.

The `tab_id` and `group_id` you pass create the tab and group. To nest one tab under another, see [Sub-Tabs](Sub-Tabs).

For settings that require callbacks, see [Advanced Settings](Advanced-Settings).
