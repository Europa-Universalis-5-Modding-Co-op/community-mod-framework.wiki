# Custom Alerts

The Custom Alerts system allows mods to display dynamic, dismissable notifications in the in-game alert bar. Alerts are color-coded and interactive -- players can click them to trigger an effect, or right-click to dismiss.

![Custom Alerts](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/custom_alerts.png)

## Setup

Each alert requires two things: **localization keys** and a **Scripted GUI**.

### Localization

Create localization keys following this pattern, where `<root_key>` is your alert identifier:

```yaml
l_english:
 cmf_alert_example: "cmf_alert_example"
 cmf_alert_example_color: "orange"
 cmf_alert_example_icon: "@advance!"
 cmf_alert_example_name: "Some Alert"
 cmf_alert_example_tooltip: "This is a dynamic custom alert."
```

| Key | Description |
|-----|-------------|
| `<root_key>` | Must be self-referential (key and value are the same) |
| `<root_key>_color` | Alert color: `blue`, `orange`, `red`, `red_war`, `black`, `yellow`, `green`, or `purple` |
| `<root_key>_icon` | Text icon (e.g. `@advance!`) |
| `<root_key>_name` | Tooltip header text |
| `<root_key>_tooltip` | Tooltip body text |

### Scripted GUI

Create a Scripted GUI whose name matches the root localization key. This runs when the player clicks the alert:

```
cmf_alert_example = {
	scope = country

	effect = {
		# Your custom code runs when player clicks the alert
	}
}
```

The player country is automatically set as the root scope.

## API

All effects require **country scope**.

### Show an Alert

```
cmf_show_alert = {
	alert = cmf_alert_example
}
```

### Remove an Alert

```
cmf_remove_alert = {
	alert = cmf_alert_example
}
```

### Check if an Alert is Shown

```
cmf_is_alert_shown = {
	alert = cmf_alert_example
}
```

## Notes

- Alerts are stored in a country-scoped variable list (`cmf_active_alerts`).
- Players can dismiss alerts by right-clicking them.
- Clicking an alert executes its Scripted GUI and then removes it.
