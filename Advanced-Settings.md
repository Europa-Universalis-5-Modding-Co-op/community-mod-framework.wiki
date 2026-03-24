These setting types require callbacks and are more involved than the auto-apply types on the [Registering Settings](Registering-Settings) page. The **[CMM Visual Editor](CMM-Visual-Editor)** fully supports both text and settings list types, including generating the required callbacks.

| Setting | Registration Effect | Description |
|---------|-------------------|-------------|
| [Text](Text) | `cmm_register_text_setting` | Free-form text input (singleplayer only) |
| [Settings List](Settings-List) | `cmm_register_settings_list` | Table of items with per-row fields |

Text settings use a scripted effect callback. Settings lists use a Scripted GUI callback. See each page for details.
