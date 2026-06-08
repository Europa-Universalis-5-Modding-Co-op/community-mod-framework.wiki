The Action Bar is a shared UI bar where mods can place interactive buttons. Players can reposition the bar (top, bottom-left, or bottom-right) and toggle individual buttons on or off from the **Action Bar** tab of the **Community Mod Framework** entry in the mod menu. The mod menu button itself appears in that toggle list as the first row, so it can be hidden the same way. The top position renders buttons as tabs, while the bottom positions render them as small icon buttons. The default position is bottom-right. The action bar hides itself when no buttons remain visible.

![Action Bar](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/CMF_Action_Bar.png)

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

## Handling Button Clicks

When a player clicks an action bar button, CMF fires the `cmf_on_callback` on_action. To run custom logic, hook into the callback and check `var:cmf_callback`:

```
# In your on_action file (in_game/common/on_action/):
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

## Hiding the Action Bar

The entire action bar can be hidden by setting the `cmf_hide_action_bar` GUI variable. This is useful for mods that need to temporarily suppress the bar (e.g. during a custom UI overlay):

```
# In a .gui file — hide the action bar
on_action = "[GetVariableSystem.Set('cmf_hide_action_bar', 'yes')]"

# Show it again
on_action = "[GetVariableSystem.Clear('cmf_hide_action_bar')]"
```

## Supported Colors

Button colors include: `blue`, `gold`, `gold_dark`, `silver`, `bronze`, `green`, `red`, `dark_red`, `light_red`, `purple`, `dark_purple`, `yellow`, `mid_yellow`, `brown_leather`, `bone`, `grey`, `white`, `paper`, `light_paper`, `turquoise`, `dark_turquoise`, `light_blue`, `mid_blue`, `light_green`, `mid_green`, `mid_red`, `dark_green`, `wood_brown`, `market_green`, `market_blue`, `market_red`, `enemy_red`, `allied_blue`, `intense_brown`, and more.

## Notes

- Buttons are registered globally in a list called `cmf_action_bar_elements`.
- Each country has its own visibility list (`cmf_action_bar_active_elements`) so players can toggle individual buttons on/off from the Action Bar tab in the mod menu.
- Button visibility settings persist across saves.
