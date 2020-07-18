Melon's key feature, and the source of its name, are **Melons**. The name used for small bits of information stored in Melon's internal database arranged by keys that can be searched through using the `!melon [search]` command.

Pre-written Melons are organized in categories by the developers, which can be enabled on a guild-by-guild basis. Additionally, guild administrators can enable custom guild melons that can be edited by everyone in the guild with the role that Melon creates for this purpose. This role should not be deleted under any circumstances, although it can be renamed and edited otherwise.

* [`!melon`](#melon-search)
* [Melon Management](#melon-management)
* [Guild Melons](#guild-melons)

## `!melon [search]`

Using this command will allow you to use [Fuzzle](https://github.com/Dan6erbond/Fuzzle) to search through all the available Melons in the guild. Up to three suggestions will be made by Melon, in which case the bot will add numbered reactions that can be selected to pick the search result that should be displayed. If the search matches the exact key of a Melon, the Melon's value will be displayed instead.

![Anmerkung 2020-07-18 115333](https://user-images.githubusercontent.com/32235074/87850025-5493d400-c8ed-11ea-8ec7-437a5b612eb2.jpg)

## Melon Management

Default Melons are organized into categories and can be used in any guild if enabled. Some of them might be enabled by default within a guild, while others need to be explicitly enabled and can be disabled via the respective commands. Additionally, an overview of those categories, as well as the Melons within them can be gained with the utility commands:

 - **`!meloncats`:** Shows an overview of all the available Melon categories that can be enabled in the guild with `!enablecat`.
 - **`!meloncat [cat]`:** Shows a list of all the Melons within the specified category. This command can only be used for categories already enabled in the guild.
 - **`!enablecat [cat]`:** Enables a Melon category within the guild, which will add it to the searchable Melons when users call `!melon [search]`. This command may only be used by guild administrators.
 - **`!disablecat [cat]`:** Disables a Melon category within the guild, as the reverse operator for `!enablecat`.
 - **`!melonstats`:** Prints a raw overview of all the Melons enabled in the guild with their usage in brackets, sorted by their popularity.

## Guild Melons

Other than the default Melons, guilds can create custom Melons that are always enabled, and can be edited by anyone carrying the `🍉 Melon Role` initially created by Melon. These Melons will be included in statistical overviews and may be viewed by the developers.

### `!enableguidmelons`

Initially, in order to enable custom Melons, this command must be called. It will create the `🍉 Melon Role` and allow for the editing to take place using the commands detailed below.

### `!addmelon [key]`

This command will guide the user through the process of creating a Melon. A key as well as the value of the Melon must be supplied, after which the entry will be made, and the Melon can be viewed using either `!melon [search]` or `!rawmelon [key]`.

### `!editmelon [key]`

Editing Melons is possible as well. If the key isn't supplied in the original command message, the bot will prompt you for it, and then the new content of the Melon can be submitted as with `!addmelon`.

### `!delmelon [key]`

Just like with the above two commands, the key of the Melon to be deleted must be supplied, otherwise Melon will prompt you for it. Afterwards Melon will ask for a confirmation of the command, and then permanently delete the Melon from the database.

### `!addtags [key]`

In order to make it easier to search for Melons, tags can be added. Once the key of the Melon is known, all the tags to be applied to the Melon can be supplied, which are separated by spaces and reused if they're already present in the database.