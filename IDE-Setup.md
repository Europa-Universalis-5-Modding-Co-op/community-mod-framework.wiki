Since CMF is a dependency mod, the [Paradox Language Support](https://github.com/DragonKnightOfBreeze/Paradox-Language-Support) plugin for IntelliJ-based IDEs will not recognize CMF's effects, triggers, and script values by default. You'll see false errors for any CMF or CMM API calls until you add CMF as a mod dependency in the plugin settings.

## Adding CMF as a Mod Dependency

1. Press **Ctrl+Alt+M** to open the Paradox Language Support mod settings dialog.

![Paradox Language Support settings dialog](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/CMF_Intellij_PLT_Mod_Dependencies.png)

2. Click the **Mod Dependencies** dropdown to expand it.

![Mod Dependencies dropdown](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmf/CMF_Intellij_PLT_Add_Dependency.png)

3. Click the **+** button to add a new dependency.

4. Select **Community Mod Framework** from the list. It will be located at:
   ```
   Steam\steamapps\workshop\content\3450310\3692202776
   ```

![Selecting Community Mod Framework](images/ide-setup-select-cmf.png)

5. Press **OK** to confirm.

After this, the plugin will index CMF's script files and resolve all `cmf_` and `cmm_` effects, triggers, and script values without errors.
