CMF provides shared on_action hooks. Hook into them the same way as `cmf_on_mod_registration`.

## Game Start & Load Hooks

Vanilla `on_game_start` fires before the country selection screen, so player-scoped effects (`is_ai = no`) don't work there because no country has been selected yet.

### on_game_started_after_lobby

Fires once on a **new game** when the in-game UI is created, after the player has selected their country. Use this for one-time setup that needs the map and countries loaded (changing cultures, religions, nations, etc.).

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

### on_game_load

Fires every time a **save game is loaded**, including from the country selection screen. Does not fire on new games.

```
# in_game/common/on_action/your_on_actions.txt
on_game_load = {
	on_actions = {
		your_mod_on_save_loaded
	}
}

your_mod_on_save_loaded = {
	effect = {
		# Runs on every save load
	}
}
```

### on_game_load_after_lobby

Fires every time a **save game is loaded**, only after the player has passed the country selection screen. Does not fire on new games or when loading a save to the country selection screen.

```
# in_game/common/on_action/your_on_actions.txt
on_game_load_after_lobby = {
	on_actions = {
		your_mod_on_save_loaded_after_lobby
	}
}

your_mod_on_save_loaded_after_lobby = {
	effect = {
		# Runs on every save load, only after passing country selection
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
