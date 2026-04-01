CMF provides general-purpose scripted effects and triggers that any mod can use independently of the Mod Menu, Action Bar, or Alerts features.

## cmf_suppress

Silences "used but never set" and "set but never used" engine warnings for variables and flags. Call inside an `always = no` dead branch:

```
if = {
	limit = { always = no }
	cmf_suppress = { v = my_variable }
	cmf_suppress = { v = my_flag_name }
}
```

See [cmf_suppress Effect](Warning-Suppression) for details.

## cmf_change_variable_map

Helper effects for updating variable map entries. Vanilla `add_to_variable_map` does not overwrite an existing key — these remove the key first, then add the new value.

| Effect | Description |
|--------|-------------|
| `cmf_change_variable_map` | Update a country-scoped variable map entry |
| `cmf_change_local_variable_map` | Update a local variable map entry |
| `cmf_change_global_variable_map` | Update a global variable map entry |

```
cmf_change_variable_map = {
	name = my_map
	key = flag:my_key
	value = 42
}
```

See [cmf_change_variable_map Effect](cmf_change_variable_map-Effect) for details.

## is_host

Trigger that checks if the current country is controlled by the host player. Always evaluates to yes in singleplayer.

```
if = {
	limit = {
		is_host = yes
	}
	# Runs if the country is controlled by the host
}
```

See [is_host Trigger](is_host-Trigger) for details.
