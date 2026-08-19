![CMF Banner](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/CMF_Banner.png)

The Community Mod Framework is a shared mod framework for Europa Universalis 5. It provides a set of features that mods can use to integrate with the game without conflicting with each other.

The framework is designed to be invisible when no dependent mods are active.

## Getting Started

The fastest way to get started with CMM settings is the [CMM Visual Editor](CMM-Visual-Editor), a browser-based tool that generates all required files with no manual scripting. For manual setup, see [Basic Setup](Basic-Setup).

## Features

| Feature | Description |
|---------|-------------|
| [Community Mod Menu](Community-Mod-Menu) | Shared in-game settings UI for mods |
| [CMM Visual Editor](CMM-Visual-Editor) | Browser-based tool for creating CMM settings without scripting |
| [Action Bar](Action-Bar) | Custom action bar with configurable buttons |
| [Custom Alerts](Custom-Alerts) | Dynamic alerts in the in-game alert bar with configurable click behavior |
| [Mod Banners](Mod-Banners) | Display your mod as a banner on the pre-game lobby screen |
| [Mod Action Log](Mod-Action-Log) | Global in-game log for recording mod actions with actor and arguments |
| [On-Action Hooks](On-Action-Hooks) | Post-lobby game start/load hooks, country transfer, and recurring pulses |
| [Improved Vanilla Top-Level Widget Overrides](Improved-Vanilla-Top-Level-Widget-Overrides) | Extracted vanilla type/template definitions so your override only needs the top-level widget itself |
| [Dependency Check Popup](Dependency-Check-Popup) | Main menu popup that auto-enables CMF when missing |
| [is_host Trigger](is_host-Trigger) | Trigger to check if the current country is controlled by the host |
| [Mod Detection](Mod-Detection) | Detect whether another mod is active with cmf_is_mod_active |
| [Warning Suppression](Warning-Suppression) | Suppress engine warnings for variables and flags |
| [GUI Macros](GUI-Macros) | NAND, NOR, XOR logical operators |
| [Community Mod Toolkit](Community-Mod-Toolkit) | Development tools for EU5 mod authors |

## Links

- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3692202776)
- [GitHub Repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework)
- [Example Mod (GitHub)](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/tree/main/submods/cmf-example-mod)
