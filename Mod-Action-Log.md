![CMF Log](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/workshop/7-CMF_Log.jpg)

The Mod Action Log provides a shared, global in-game log where mods can record mod actions. The log is accessible through a button in the mod menu. This can be used for various purposes, but notably as a public log in multiplayer for host-tool actions.

## Use

All effects require **country scope** (the actor performing the action).

### Log an Action

```
cmf_log = {
	action = my_mod_action_key
}
```

The current country scope is stored as the actor. The `action` argument is a flag whose name is used as a localization key.

### Log with Arguments (Localization Keys)

Entry text renders as: **[arg1] [action] [arg2]**

```
cmf_log_with_args = {
	action = my_mod_transferred_to
	arg1 = paris
	arg2 = FRA
}
```

This renders as: **Paris transferred to France**.

### Log with Scope Arguments (Country Scopes)

For dynamic country references, save the countries as `cmf_log_arg1` and `cmf_log_arg2` scopes, then call the scope variant:

```
scope:source_country = { save_scope_as = cmf_log_arg1 }
scope:target_country = { save_scope_as = cmf_log_arg2 }
cmf_log_with_scope_args = { action = my_mod_transferred_to }
```

Country names are resolved automatically via `.GetCountry.GetName`. This renders as e.g. **Spain transferred to France** using the actual in-game country names.

### Log with a Single Scope Argument

When you only have one country scope argument, save it as `cmf_log_arg2` (the second position in the rendered text) and call the single-arg variant:

```
scope:target_country = { save_scope_as = cmf_log_arg2 }
cmf_log_with_scope_arg = { action = my_mod_allied_with }
```

This renders as: **allied with France** (no arg1, just action + arg2).

### Clear the Mod Action Log

```
cmf_clear_log = yes
```

Removes all entries. The "Clear Mod Action Log" button in the UI is automatically hidden in multiplayer to prevent the host from erasing the log.

## Localization

Action and argument localization keys are defined by the mod:

```yaml
l_english:
 my_mod_action_key: "declared independence"
 my_mod_transferred_to: "transferred to"
```

For `cmf_log_with_args`, `arg1` and `arg2` are also localization keys. Use game-provided keys for provinces and countries, or define your own:

```yaml
l_english:
 paris: "Paris"
```

## Viewing the Mod Action Log

The log is accessed through the **Mod Action Log** button in the Mod Menu under **Mod Menu > General > Session**. Clicking it toggles the right panel between settings and the log view. Clicking any mod row returns to the settings view.

Each entry displays the actor's country coat of arms, country name, and the formatted action text.

## Notes

- Log entries are stored globally (all players see the same log).
- The log currently supports up to 200 entries. After that, new entries are silently dropped until the log is cleared.
- The "Clear Mod Action Log" button is hidden in multiplayer.
