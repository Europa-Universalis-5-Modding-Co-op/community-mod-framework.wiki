# Community Mod Framework (CMF)

![CMF Banner](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/banner.png)

The Community Mod Framework is a shared mod framework for Europa Universalis 5. It provides a set of features that mods can use to integrate with the game without conflicting with each other.

The framework is designed to be invisible when no dependent mods are active.

## Features

| Feature | Description |
|---------|-------------|
| [Custom Alerts](Custom-Alerts) | Dynamic, dismissable alerts in the in-game alert bar |
| [Action Bar Elements](Action-Bar-Elements) | Custom buttons in the game's action bar |
| [is_host](is_host) | Trigger to check if the current country is controlled by the host |

## Community Mod Menu (CMM)

CMM is a shared in-game settings UI that allows multiple mods to hook into a single menu through a registration API. It supports toggles, sliders, dropdowns, buttons, text inputs, and settings lists.

| Page | Description |
|---------|-------------|
| [CMM Visual Editor](CMM-Visual-Editor) | Create settings without writing code |
| [Basic Setup](Basic-Setup) | How to set up a mod integration by hand |
| [Toggle](Toggle) | On/off boolean setting |
| [Dropdown](Dropdown) | Selection from a list of options |
| [Button](Button) | Action button that triggers an effect |
| [Numeric](Numeric) | Numeric stepper with min/max/step |
| [Slider](Slider) | Draggable slider control |
| [Text](Text) | Free-form text input (singleplayer only) |
| [Settings List](Settings-List) | Table of items with per-row fields |
| [Global Settings](Global-Settings) | Host-only settings shared across all players |
| [Conditional Visibility](Conditional-Visibility) | Conditionally show or hide settings |
| [Localization](Localization) | Localization key reference |

## Links

- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3605358788)
- [GitHub Repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework)
- [Example Mod (GitHub)](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/tree/main/submods/cmf-example-mod)
