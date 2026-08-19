The Custom Alerts system allows mods to display dynamic notifications in the in-game alert bar. Alerts are color-coded and interactive: players can left-click them to trigger an effect, right-click to hide them, or shift+right-click to mute them, like vanilla alerts.

![Custom Alerts](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/CMF_Custom_Alerts.png)

## Use

All effects require **country scope**.

### Show an Alert

```
cmf_show_alert = {
	alert = cmf_alert_example
}
```

The alert stays on the bar until you remove it. Showing an alert the player has hidden or muted does not put it back on the bar.

### Remove an Alert

```
cmf_remove_alert = {
	alert = cmf_alert_example
}
```

Removing an alert also clears the player's hidden state for it, so removing and re-showing it puts it back on the bar. Muted state persists.

### Check if an Alert is Active

```
cmf_is_alert_active = {
	alert = cmf_alert_example
}
```

`cmf_is_alert_hidden` and `cmf_is_alert_muted` check whether the player has hidden or muted an alert:

```
cmf_is_alert_hidden = {
	alert = cmf_alert_example
}

cmf_is_alert_muted = {
	alert = cmf_alert_example
}
```

### Left-Click Behavior

Left-clicking an alert fires the `cmf_on_callback` on_action. The alert stays on the bar, so the callback fires on every click. To remove the alert when it is left-clicked instead:

```
cmf_set_alert_remove_on_click = {
	alert = cmf_alert_example
}
```

To open a lateral view or a lateral view group on left-click, in addition to the callback:

```
cmf_set_alert_open_view = {
	alert = cmf_alert_example
	view = economy
}

cmf_set_alert_open_group = {
	alert = cmf_alert_example
	group = advances_group
}
```

The names are the vanilla lateral view and group names (for example `economy`, `diseases`, or `advances_group`).

To open your own window on left-click:

```
cmf_set_alert_open_window = {
	alert = cmf_alert_example
	window = my_mod_window_open
}
```

Left-clicking the alert sets the GUI variable `my_mod_window_open`. Gate your window's `visible` on it, and clear it to close the window:

```
visible = "[GetVariableSystem.Exists('my_mod_window_open')]"
```

```
on_action = "[GetVariableSystem.Clear('my_mod_window_open')]"
```

Set at most one of `view`, `group`, and `window` per alert.

### Handling Alert Clicks

When a player left-clicks an alert, CMF fires the `cmf_on_callback` on_action. To run custom logic when an alert is clicked, hook into the callback and check `var:cmf_callback`:

```
# In your on_action file (in_game/common/on_action/):
cmf_on_callback = {
	on_actions = { my_mod_on_callback }
}

my_mod_on_callback = {
	effect = {
		if = {
			limit = { var:cmf_callback = flag:cmf_alert_example }
			# Runs when the example alert is clicked
		}
	}
}
```

This is the same callback used by [CMM setting changes](Reading-Setting-Values#reacting-to-changes) and [action bar buttons](Action-Bar#handling-button-clicks).

### Reacting to Clicks in GUI

Left-clicking an alert also sets the GUI variable `cmf_active_alert` to the alert's root key. Read it with the `VariableSystem` in `.gui` code:

```
visible = "[GetVariableSystem.HasValue('cmf_active_alert', 'cmf_alert_example')]"
```

The variable stays set until something clears it (`GetVariableSystem.Clear('cmf_active_alert')`).

### Player Hide and Mute

Right-clicking an alert hides it: it leaves the bar until you remove and re-show it. Shift+right-clicking mutes it: it stays off the bar across remove and show cycles until the player unmutes it. Hidden and muted mod alerts are listed in the vanilla Alerts Menu (the count button at the end of the alert bar) under their own categories, where right-clicking an entry restores or unmutes it.

### Localization

Create localization keys following this pattern, where `<root_key>` is your alert identifier:

```yaml
l_english:
 cmf_alert_example_color: "orange"
 cmf_alert_example_icon: "@advance!"
 cmf_alert_example_name: "Some Alert"
 cmf_alert_example_tooltip: "This is a dynamic custom alert."
```

| Key | Description |
|-----|-------------|
| `<root_key>_color` | Alert color: `blue`, `orange`, `red`, `red_war`, `black`, `yellow`, `green`, or `purple` |
| `<root_key>_icon` | Text icon (e.g. `@advance!`) |
| `<root_key>_name` | Tooltip header text |
| `<root_key>_tooltip` | Tooltip body text |
| `<root_key>_left_click` | Optional. Left-click button text; defaults to the vanilla Open text |

> **Note:** You may optionally add a self-referential root key (`cmf_alert_example: "cmf_alert_example"`) to suppress warnings from the Paradox Language Tools plugin.
