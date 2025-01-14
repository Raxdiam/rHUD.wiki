## Installation
1. Place the `rhud` folder into your server's `resources` folder.
2. Add the line `start rhud` **or** `ensure rhud` somewhere in your server config.
3. Add the line `exec @rhud/permissions.cfg` somewhere in your server config **before** the line added in step 2.

<br />

## Localization (v1.5.0+)
Locale files are stored in `rhud/locale` as JSON files. By default rHUD is localized to English (`en-US.json`).
<br />To translate rHUD:
1. **Copy and Rename the Locale File**
<br />Make a copy of `en-US.json` within the `rhud/locale` folder and rename it to the relevant [locale code](https://github.com/Raxdiam/rHUD/blob/main/documents/locale_codes.md). Renaming the file to a locale code is optional but recommended.
2. **Translate the Values, not the Keys**
<br />Since the contents of the locale file is JSON, it is made up of keys and values.
<br />For example, the line `"config.title": "Config",` is a key and value pair. `"config.title"` is the key, and `"Config"` is the value.
<br />Translate **only the values**; the keys must remain the same.
3. **Edit the Config File**
<br />Open rHUD's `config.lua` file and change the `general > locale` option to the name of the locale file you just created, but without the `.json` extension.
<br />For example, if file's name is `de-DE.json`, then the option in the config should be `'de-DE'`.

<br />

## Editing Weapon Icons
- Weapon icons are stored as PNG files in `rhud/ui/icons`
- Weapon icons will always appear as a solid color with an outline in-game; any details in the image itself will not be visible
- The image format of the icon does not matter so long as there are transparent pixels around the shape
   - If a format that does not support transparency is used, it will appear as a solid-colored rectangle in-game

### How to add icons
1. Edit `rhud/data/weapons.json` to include the ID (i.e. spawn code) of your weapon
2. Rename the image file to your weapon's ID followed by the image extension (ex: `weapon_myweapon.png`)
3. Move or copy the image file to `rhud/ui/icons`