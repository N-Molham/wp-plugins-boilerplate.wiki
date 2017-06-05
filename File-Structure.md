## Root directory

### Main file

The main plugin file `init.php` has plugin's header, loads the components, basic internal templates loader and loads language file.

Also includes main constants used across the plugin:

| Constant | Description|
| --- | --- |
| `WPPB_MAIN_FILE` | main file path |
| `WPPB_DIR` | plugin's directory absolute path |
| `WPPB_URI` | plugin's directory URL |
| `WPPB_DOMAIN` | plugin's text domain |

### [Grunt files](Grunt)

## Localization

`languages` folder holds the generated language files `po`, `mo`, `pot`

## Static assets

* `assets` folder includes all the static assets ex: `.css`, `.js`, `.svg`, image files, etc.
* `src` > is the source files for your JavaScript, CSS and SASS/SCSS files.
* `dist` > is the minify/compile destination for the source files.
* `last_update` > see [Grunt files](Grunt) page for details.

## [Components](Components) & [Utilities](Utilities)

`includes` folder holds any components and utilities packages which are essential for the plugin to function.