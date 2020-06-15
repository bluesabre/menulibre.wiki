# Reference Documentation

- [Menu Specification](https://standards.freedesktop.org/menu-spec/latest/)
- [Desktop Entry Specification](https://standards.freedesktop.org/desktop-entry-spec/latest/)

# Value Types

| Type          | Description                                             | Widget                    |
|---------------|---------------------------------------------------------|---------------------------|
| Boolean       | True/False, On/Off keys. Default to False/Off.          | Switch                    |
| String        | Text. Used for most standard keys.                      | Text Entry                |
| Icon String   | Text. Used for icon names and icon file paths.          | Icon Picker, File Browser |
| Locale String | Localized Text. Keys follow the pattern "Name[locale]". | Text Entry                |

# Standard Keys

## Type

There are 3 types of desktop entries: 1) `Application`, 2) `Link`, and 3) `Directory`. MenuLibre only supports `Application` and `Directory`. This option is not displayed.

**Type:** String &emsp; **Required:** Yes &emsp; **Displayed:** No

## Version

Version of the Desktop Entry Specification that the desktop entry conforms with. MenuLibre supports up to version 1.1 of the specification, and generates version 1.1-compliant entries.

**Type:** String &emsp; **Required:** No &emsp; **Displayed:** No

## Name

Specific name of the application, for example "Mozilla Firefox".

**Type:** Locale String &emsp; **Required:** Yes &emsp; **Displayed:** Yes

## GenericName

Generic name of the application, for example "Web Browser".

**Type:** Locale String &emsp; **Required:** No &emsp; **Displayed:** Yes

## NoDisplay

Do not show the application in the menu. Used to associate MIME types, so files can be opened without requiring a listing in the menu. MenuLibre combines this with the `Hidden` key as "Hide from menus".

**Type:** Boolean &emsp; **Required:** No &emsp; **Displayed:** Yes, as key "Hide from menus".

## Comment

Tooltip for the entry, for example "View sites on the Internet".

**Type:** Locale String &emsp; **Required:** No &emsp; **Displayed:** Yes

## Icon

Icon to display in the file manager, menus, and elsewhere. If the value is an absolute path, the given file with be used. Otherwise, the icon will be used according to the [Icon Theme Specification](http://freedesktop.org/wiki/Standards/icon-theme-spec).

**Type:** Icon String &emsp; **Required:** No &emsp; **Displayed:** Yes, as the icon button

## Hidden

Otherwise known as `Deleted`. Used to hide entries installed system-wide, and is strictly equivalent to the entry not existing at all. MenuLibre combines this with the `NoDisplay` key as "Hide from menus".

**Type:** Boolean &emsp; **Required:** No &emsp; **Displayed:** Yes, as key "Hide from menus".

## OnlyShowIn / NotShowIn

A semicolon-separated list of Strings identifying the desktop environments that should (not) display the desktop entry. The list is compared to the values found in the `$XDG_CURRENT_DESKTOP` environment variable.

Possible values include: `Budgie`, `Cinnamon`, `EDE`, `GNOME`, `KDE`, `LXDE`, `LXQt`, `MATE`, `Pantheon`, `Razor`, `ROX`, `TDE`, `Unity`, `XFCE`, and `Old`

**Type:** String(s) &emsp; **Required:** No &emsp; **Displayed:** Yes

## DBusActivatable

Whether D-Bus activation is supported for this application. If true, implementations should launch the application by sending a D-Bus message. See [D-Bus Activation](https://specifications.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html#dbus) for more information.

**Type:** Boolean &emsp; **Required:** No &emsp; **Displayed:** Yes

## TryExec

## Exec

## Path

## Terminal

## Actions

## MimeType

## Categories

## Implements

## Keywords

## StartupNotify

## StartupWMClass

## PrefersNonDefaultGPU