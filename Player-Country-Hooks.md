CMF provides shared on_actions that fire for each human player's country. Hook into them the same way as `cmf_on_mod_registration`.

## Post-Lobby Hooks

Vanilla `on_game_start` fires before the country selection screen, so player-scoped effects (`is_ai = no`) don't work there because no country has been selected yet. CMF provides two post-lobby hooks that fire after the player has selected their country:

### on_game_started_after_lobby

Fires once on a **new game** when the in-game UI is created. Use this for one-time setup that needs the map and countries loaded (changing cultures, religions, nations, etc.).

```
# in_game/common/on_action/your_on_actions.txt
on_game_started_after_lobby = {
	on_actions = {
		your_mod_on_new_game
	}
}

your_mod_on_new_game = {
	effect = {
		# Runs once on new game, after country selection
	}
}
```

### on_game_loaded_after_lobby

Fires every time a **save game is loaded**. Does not fire on new games.

```
# in_game/common/on_action/your_on_actions.txt
on_game_loaded_after_lobby = {
	on_actions = {
		your_mod_on_save_loaded
	}
}

your_mod_on_save_loaded = {
	effect = {
		# Runs on every save load, after country selection
	}
}
```

## Recurring Hooks

These are slightly more efficient than each mod individually checking `is_ai = no`.

### Yearly

`cmf_yearly_human_country_pulse` fires once per year for each human player's country.

```
# in_game/common/on_action/your_on_actions.txt
cmf_yearly_human_country_pulse = {
	on_actions = {
		your_mod_on_yearly
	}
}

your_mod_on_yearly = {
	effect = {
		# Runs once per year for each human player's country
	}
}
```

### Monthly

`cmf_monthly_human_country_pulse` fires once per month for each human player's country.

```
# in_game/common/on_action/your_on_actions.txt
cmf_monthly_human_country_pulse = {
	on_actions = {
		your_mod_on_monthly
	}
}

your_mod_on_monthly = {
	effect = {
		# Runs once per month for each human player's country
	}
}
```
