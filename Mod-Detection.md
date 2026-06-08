CMF tracks which mods are active in the current game so you can detect whether another mod is loaded. This is useful for cross-mod compatibility and optional integration.

## cmf_is_mod_active

`cmf_is_mod_active` returns true when a mod with the given id is active in the current game.

```
if = {
	limit = {
		cmf_is_mod_active = { mod_id = some_other_mod }
	}
	# This will run only when some_other_mod is loaded
}
```

The `mod_id` is the same id the mod registers with. 


## cmf_register_mod

Any mod that registers CMM settings is registered automatically. If your mod does not register any CMM settings, call `cmf_register_mod` so other mods can detect it. Call it from your `cmf_on_mod_registration` hook:

```
# in_game/common/on_action/your_on_actions.txt
cmf_on_mod_registration = {
	on_actions = {
		your_mod_on_register
	}
}

your_mod_on_register = {
	effect = {
		cmf_register_mod = { mod_id = your_mod_id } # The mod id can be anything you choose, but using something too simple can result in conflicts
	}
}
```