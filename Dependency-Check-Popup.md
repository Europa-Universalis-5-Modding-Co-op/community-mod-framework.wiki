# Dependency Check Popup

CMF provides a ready-made main menu popup that notifies players when a mod requires the Community Mod Framework but it isn't enabled. The popup is fully translated into all EU5-supported languages and handles everything automatically.

## Behavior

When a player launches the game with your mod enabled but CMF not active, a popup appears on the main menu with three options:

- **Enable** — Shown when CMF is installed locally. Automatically adds CMF to the active playset and applies changes, restarting the game with CMF enabled.
- **Open Workshop** — Shown when CMF is not installed. Opens the Steam Workshop so the player can subscribe. Once subscribed, CMF is automatically enabled and applied.
- **Ignore** — Dismisses the popup for the session.

The popup does not appear when CMF is already active.

## Setup

Download `cmf-dependency-check.zip` from the [latest release](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/releases) and extract it into your mod's root folder:

```
your-mod/
  main_menu/
    gui/
      cmf_dependency_check.gui
```

No localization files, script changes, or additional configuration needed — the file is entirely self-contained.
