CMF provides an `is_host` trigger to check if the current country is controlled by the host player.

```
if = {
	limit = {
		is_host = yes
	}
	# This will run if the country is controlled by the host
}
```

This always evaluates to yes in singleplayer.

## cmf_can_use_unrestricted_tools

`cmf_can_use_unrestricted_tools` is true when the "Enable Unrestricted Tools" setting (labelled "Enable Host-Only Tools" in multiplayer) is on *and* this country is the host (or in singleplayer). Use it to gate restricted features not meant for normal play.

```
if = {
	limit = {
		cmf_can_use_unrestricted_tools = yes
	}
	# This will run if the country is controlled by the host and unrestricted tools are enabled
}
```

This already covers the `is_host` check, so there's no need to combine the two.

## cmm_set_requires_unrestricted_tools_enabled

Marks a CMM setting as requiring the master "Enable Unrestricted Tools" setting. Marked settings stay visible in the menu but are not editable unless the master toggle is on. Call it after the setting registration effect:

```
cmm_register_global_bool_setting = {
	mod_id = your_mod
	setting_id = enable_cheat_thing
	tab_id = general
	group_id = session
	default_value = 0
}
cmm_set_requires_unrestricted_tools_enabled = {
	mod_id = your_mod
	setting_id = enable_cheat_thing
}
```
