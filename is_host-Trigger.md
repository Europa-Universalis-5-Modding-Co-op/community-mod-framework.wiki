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

CMF also provides a companion trigger, `cmf_can_use_unrestricted_tools`, that is true when the "Enable Unrestricted Tools" setting (labelled "Enable Host-Only Tools" in multiplayer) is on *and* this country is the host (or in singleplayer). Use it to gate restricted features not meant for normal play — e.g. unrestricted state transfer.

```
if = {
	limit = {
		cmf_can_use_unrestricted_tools = yes
	}
	# This will run if the country is controlled by the host and unrestricted tools are enabled
}
```

`cmf_can_use_unrestricted_tools` internally checks `is_host`, so there is no need to combine the two.

## cmm_set_requires_unrestricted_tools_enabled

Individual CMM settings can be marked as requiring the master "Enable Unrestricted Tools" setting to be on — the CMM menu will disable editing of marked settings unless that setting is enabled. Call `cmm_set_requires_unrestricted_tools_enabled` after the setting registration effect:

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

Marked settings are still visible in the CMM menu, just not editable until the player opts in via the master "Enable Unrestricted Tools" toggle. Combine with `cmf_can_use_unrestricted_tools` in script to gate the feature at runtime.
