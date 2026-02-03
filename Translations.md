## How to translate

If you want to help translate this project into your language, you can do the following:

1. Download the latest [English language file](https://codeberg.org/ltguillaume/music-folder-player/raw/branch/main/music.lang.en.ini) and rename the file, changing `en` into your 2-letter [language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
1. Translate all the strings (see the pointers below) and test if they are shown properly on your own installation
1. Create either an issue or a pull request that includes the new translation file

## Some pointers
- Double quotes `"` need to be escaped with a backslash: `\"`
- `L: ` means _left mouse button_ (or _tap_ on touch devices), translate accordingly
- `R: ` means _right mouse button_ (or _long-press_ on touch devices), translate accordingly
 `\n ` is used for newlines, please do not change
- ~~`(?)` at the end of strings are the hotkeys, please do not change them~~ Is now added programmatically

## Why not use Codeberg's Weblate instance?
I tried, and it's by far the worst experience I've ever had with translation software, as a translator and a developer:
1. Weblate simply ignores some INI entries for some unknown reason
1. People start overwriting perfectly fine translations with random machine translations for no reason
1. The order of the created INI files is all wrong and entries are missing
1. The software is overly complicated, the administration part is void of all logic and the manual is a piece of shit that only lets you go around in circles
