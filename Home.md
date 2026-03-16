![CMF Banner](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/banner.png)

The Community Mod Framework is a shared mod framework for Europa Universalis 5. It provides a set of features that mods can use to integrate with the game without conflicting with each other.

The framework is designed to be invisible when no dependent mods are active.

## Features

| Feature | Description |
|---------|-------------|
| [Custom Alerts](Custom-Alerts) | Dynamic, dismissable alerts in the in-game alert bar |
| [Action Bar Elements](Action-Bar-Elements) | Custom buttons in the game's action bar |
| [is_host Trigger](is_host-Trigger) | Trigger to check if the current country is controlled by the host |

## Community Mod Menu (CMM)

CMM is a shared in-game settings UI that allows multiple mods to hook into a single menu through a registration API. It supports toggles, sliders, dropdowns, buttons, text inputs, and settings lists.

| Page | Description |
|---------|-------------|
| [CMM Visual Editor](CMM-Visual-Editor) | Create settings without writing code |
| [Basic Setup](Basic-Setup) | How to set up a mod integration by hand |
| [Registering Settings](Registering-Settings) | All supported setting types |
| [Reading Setting Values](Reading-Setting-Values) | How to access setting values in your mod |
| [Global Settings](Global-Settings) | Host-only settings shared across all players |
| [Conditional Visibility](Conditional-Visibility) | Conditionally show or hide settings |
| [Localization](Localization) | Localization key reference |

## [Community Mod Toolkit (CMT)](Community-Mod-Toolkit)

A companion set of development tools for EU5 mod authors: CMM Visual Editor, Steam Workshop upload tool, and automated translation tool.

## Links

- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3605358788)
- [GitHub Repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework)
- [Example Mod (GitHub)](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/tree/main/submods/cmf-example-mod)
