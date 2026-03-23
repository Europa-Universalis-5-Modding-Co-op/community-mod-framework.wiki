CMF provides shared on_actions that fire for each human player's country. These are slightly more efficient than each mod individually checking `is_ai = no`.

Hook into them the same way as `cmf_on_mod_registration`.

## Yearly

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

## Monthly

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
