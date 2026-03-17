The guide below is based on the CMM Example Mod, which can be found [here on GitHub](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/tree/main/submods/cmf-example-mod), where `cmf-example-mod` is the root mod folder.

You can always use any file name you want, but they must be placed in the correct folder and have the correct file extension.

## Registration Effect

First, create an effect file such as `cmf-example-mod/in_game/common/scripted_effects/cmm_example_effects.txt`:

```
cmm_example_register_mod = { # The setup effect you create
	# This will be where you register your settings
}
```

- `cmm_example_register_mod` -- this is your registration effect and can be named whatever you want.

## On Action Hook

Secondly, create an `on_action` file such as `cmf-example-mod/in_game/common/on_action/cmm_example_on_action.txt`:

```
cmm_on_mod_registration = {
	on_actions = {
		cmm_example_on_register_mod    # The on_action you create below.
	}
}

cmm_example_on_register_mod = {
	effect = {
		cmm_example_register_mod = yes # The registration effect you created previously.
	}
}
```

- `cmm_on_mod_registration` -- the `on_action` provided by CMM. This is how CMM will know to run your registration effect.
- `cmm_example_on_register_mod` -- your on_action that runs your registration effect. Can be named whatever you want.
- `cmm_example_register_mod` -- the effect we created above. Must match the name you chose before.

## Scripted GUI & Localization Files

Then create a **Localization** file and (if needed) a **Scripted GUI** file:

- `cmf-example-mod/main_menu/localization/english/cmm_example_mod_l_english.yml`
- `cmf-example-mod/in_game/common/scripted_guis/cmm_example_scripted_gui.txt`

Bool, dropdown, numeric, and slider settings are auto-applied and do not require a Scripted GUI callback. You only need a Scripted GUI file if you use button settings, settings lists, optional `_on_changed` callbacks for custom side effects, or [conditional visibility](Conditional-Visibility).

## Next Steps

- [Registering Settings](Registering-Settings) -- all supported setting types
- [Reading Setting Values](Reading-Setting-Values) -- how to access setting values in your mod
- [Localization](Localization) -- localization key reference
