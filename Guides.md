## Installation
1. Place the `rhud` folder into your server's `resources` folder.
2. Add the line `start rhud` **or** `ensure rhud` somewhere in your server config.
3. Add the line `exec @rhud/permissions.cfg` somewhere in your server config **before** the line added in step 2.

<br />

## Localization <sup><sub>*v1.5.0+*</sub></sup>
Locale files are stored in `rhud/locale` as JSON files. By default rHUD is localized to English (`en-US.json`).\
To translate rHUD:
1. **Copy and Rename the Locale File**\
Make a copy of `en-US.json` within the `rhud/locale` folder and rename it to the relevant [locale code](https://github.com/Raxdiam/rHUD/blob/main/documents/locale_codes.md). Renaming the file to a locale code is optional but recommended.
2. **Translate the Values, not the Keys**\
Since the contents of the locale file is JSON, it is made up of keys and values.\
For example, the line `"config.title": "Config",` is a key and value pair. `"config.title"` is the key, and `"Config"` is the value.\
Translate **only the values**; the keys must remain the same.
3. **Edit the Config File**\
Open rHUD's `config.lua` file and change the `general > locale` option to the name of the locale file you just created, but without the `.json` extension.\
For example, if file's name is `de-DE.json`, then the option in the config should be `'de-DE'`.

<br />

## Editing Weapon Icons <sup><sub>*v1.3.0+*</sub></sup>
- Weapon icons are stored as PNG files in `rhud/ui/icons`
- Weapon icons will always appear as a solid color with an outline in-game; any details in the image itself will not be visible
- The image format of the icon does not matter so long as there are transparent pixels around the shape
   - If a format that does not support transparency is used, it will appear as a solid-colored rectangle in-game

### How to add icons
1. Edit `rhud/data/weapons.json` to include the ID (i.e. spawn code) of your weapon
2. Rename the image file to your weapon's ID followed by the image extension (ex: `weapon_myweapon.png`)
3. Move or copy the image file to `rhud/ui/icons`

<br />

## Using Different Postals
Postal codes are supported and displayed, but rHUD does not come with its own postal map.

The default postal codes are located in `rhud/data/postals.json`.\
To use your own postal codes, simply replace the default `postals.json`[^1] with your own.

**If your postal codes file isn't working:**
1. Make sure the file name is `postals.json` and is located in the `rhud/data` folder.
2. Check the contents of your postal codes file. The format must be the same as the original postal codes file, meaning that it must be a JSON array of objects, where each object contains `code`, `x`, and `y` properties.\
Example:
   ```json
   [
     { "code": "001", "x": 57.89, "y": 7211.67 },
     { "code": "002", "x": 172.54, "y": 7081.23 },
     { "code": "003", "x": 76.15, "y": 7029.15 },
   ]
   ```



[^1]: The contents of the default `postals.json` file is originally from a postal map called [oulsen_satmap](https://github.com/Oulsen/oulsen_satmap)