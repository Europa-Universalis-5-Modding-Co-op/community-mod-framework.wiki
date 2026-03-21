CMF provides `cmf_yearly_human_country_pulse`, a yearly on_action that fires once per year for each human player's country. This is slightly more efficient than each mod individually checking `is_ai = no` in `yearly_country_pulse`.

Hook into it the same way as `cmf_on_mod_registration`:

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
