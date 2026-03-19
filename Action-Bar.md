The Action Bar allows mods to add custom buttons to the game. Buttons are configurable, can show/hide and enable/disable based on conditions, and execute custom effects when clicked. Players can toggle which buttons are displayed through a settings menu.

![Action Bar](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/action_bar.png)

## Setup

Each button requires **localization keys**. No Scripted GUI is needed.

### Localization

Create localization keys following this pattern, where `<root_key>` is your button identifier:

```yaml
l_english:
 cmf_action_bar_element_example: "cmf_action_bar_element_example"
 cmf_action_bar_element_example_color: "gold"
 cmf_action_bar_element_example_icon: "@advance!"
 cmf_action_bar_element_example_name: "Some Button"
 cmf_action_bar_element_example_tooltip: "This is a dynamic custom Action Bar Button."
```

| Key | Description |
|-----|-------------|
| `<root_key>` | Must be self-referential (key and value are the same) |
| `<root_key>_color` | Button color (see [supported colors](#supported-colors) below) |
| `<root_key>_icon` | Text icon (e.g. `@legitimacy!`) |
| `<root_key>_name` | Tooltip header text |
| `<root_key>_tooltip` | Tooltip body text |

## API

### Register a Button

```
cmf_add_action_bar_element = {
	element = cmf_action_bar_element_example
}
```

This adds the button to the global registry and every country's personal list.

### Remove a Button

```
cmf_remove_action_bar_element = {
	element = cmf_action_bar_element_example
}
```

### Show / Hide a Button

Programmatically show or hide a button for the current country without removing it from the registry:

```
cmf_hide_action_bar_element = {
	element = cmf_action_bar_element_example
}

cmf_show_action_bar_element = {
	element = cmf_action_bar_element_example
}
```

### Enable / Disable a Button

Disable a button (shown but greyed out and non-clickable) or re-enable it:

```
cmf_disable_action_bar_element = {
	element = cmf_action_bar_element_example
}

cmf_enable_action_bar_element = {
	element = cmf_action_bar_element_example
}
```

## Handling Button Clicks

When a player clicks an action bar button, CMF fires the `cmf_on_callback` on_action. To run custom logic, hook into the callback and check `var:cmf_callback`:

```
cmf_on_callback = {
	on_actions = { my_mod_on_callback }
}

my_mod_on_callback = {
	effect = {
		if = {
			limit = { var:cmf_callback = flag:cmf_action_bar_element_example }
			# Runs when the example button is clicked
		}
	}
}
```

This is the same callback used by [CMM setting changes](Reading-Setting-Values#reacting-to-changes) and [alert clicks](Custom-Alerts#handling-alert-clicks).

## Supported Colors

Button colors include: `blue`, `gold`, `gold_dark`, `silver`, `bronze`, `green`, `red`, `dark_red`, `light_red`, `purple`, `dark_purple`, `yellow`, `mid_yellow`, `brown_leather`, `bone`, `grey`, `white`, `paper`, `light_paper`, `turquoise`, `dark_turquoise`, `light_blue`, `mid_blue`, `light_green`, `mid_green`, `mid_red`, `dark_green`, `wood_brown`, `market_green`, `market_blue`, `market_red`, `enemy_red`, `allied_blue`, `intense_brown`, and more.

## Notes

- Buttons are registered globally in a list called `cmf_action_bar_elements`.
- Each country has its own visibility list (`cmf_action_bar_active_elements`) so players can toggle individual buttons on/off through the settings menu.
- Button visibility settings persist across saves.
