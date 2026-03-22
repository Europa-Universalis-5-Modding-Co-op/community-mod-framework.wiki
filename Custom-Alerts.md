The Custom Alerts system allows mods to display dynamic, dismissable notifications in the in-game alert bar. Alerts are color-coded and interactive -- players can click them to trigger an effect, or right-click to dismiss.

![Custom Alerts](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/CMF_Custom_Alerts.png)

## Setup

Each alert requires **localization keys**. No scripted GUI is needed.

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

> **Note:** You may optionally add a self-referential root key (`cmf_alert_example: "cmf_alert_example"`) to suppress warnings from the Paradox Language Tools plugin, but it is not required by EU5, and won't throw any warnings/errors in log without it.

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

### Check if an Alert is Active

```
cmf_is_alert_active = {
	alert = cmf_alert_example
}
```

## Handling Alert Clicks

When a player left-clicks an alert, CMF automatically removes it and fires the `cmf_on_callback` on_action. To run custom logic when an alert is clicked, hook into the callback and check `var:cmf_callback`:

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

## Notes

- Alerts are stored in a country-scoped variable list (`cmf_active_alerts`).
- Players can dismiss alerts by right-clicking them.
- Left-clicking an alert removes it and fires `cmf_on_callback`.
