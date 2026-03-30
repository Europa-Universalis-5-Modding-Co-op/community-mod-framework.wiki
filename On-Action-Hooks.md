CMF provides shared on_action hooks. Hook into them the same way as `cmf_on_mod_registration`.

## Game Start & Load Hooks

Vanilla `on_game_start` fires once in no scope before the country selection screen. CMF provides post-lobby hooks that follow the same pattern (fire once, no scope). Each also has a `_player_country` variant that fires in country scope for each human player, which is more efficient than each mod individually iterating `every_country`.

### on_game_start_after_lobby

Fires once on a **new game** when the in-game UI is created, after the player has selected their country. Use this for one-time setup that needs the map and countries loaded (changing cultures, religions, nations, etc.).

**No scope** — use the `_player_country` variant for country-scoped effects.

```
# in_game/common/on_action/your_on_actions.txt

# No scope — for global effects
on_game_start_after_lobby = {
	on_actions = {
		your_mod_on_new_game
	}
}

# Country scope — for player country effects
on_game_start_after_lobby_player_country = {
	on_actions = {
		your_mod_on_new_game_country
	}
}
```

### on_game_load

Fires every time a **save game is loaded**, including from the country selection screen. Does not fire on new games.

**No scope** — use the `_player_country` variant for country-scoped effects.

```
# in_game/common/on_action/your_on_actions.txt

# No scope — for global effects
on_game_load = {
	on_actions = {
		your_mod_on_save_loaded
	}
}

# Country scope — for player country effects
on_game_load_player_country = {
	on_actions = {
		your_mod_on_save_loaded_country
	}
}
```

### on_game_load_after_lobby

Fires every time a **save game is loaded**, only after the player has passed the country selection screen. Does not fire on new games or when loading a save to the country selection screen.

**No scope** — use the `_player_country` variant for country-scoped effects.

```
# in_game/common/on_action/your_on_actions.txt

# No scope — for global effects
on_game_load_after_lobby = {
	on_actions = {
		your_mod_on_save_loaded_after_lobby
	}
}

# Country scope — for player country effects
on_game_load_after_lobby_player_country = {
	on_actions = {
		your_mod_on_save_loaded_after_lobby_country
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
