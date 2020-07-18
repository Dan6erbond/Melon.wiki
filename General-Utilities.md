# General Utilities

Melon comes with a collection of general utility-based commands detailed in this section of the wiki.

## Messages

### `!rawmsg [id] [channel]` / `!quote [id] [channel]`

The `!rawmsg` and `!quote` commands work in similar ways to retrieve a message based on its ID, if supplied, otherwise the last message sent to the channel will be used. `!rawmsg` wraps the contents of the original message in \`\`\` and escapes any backticks found in the message to allow for easy viewing of the original source.

`!quote` makes use of embeds and displays the message author, date as well as the contents in an embedded field. The embed's title also contains the original message link.

![Melon by Dan6erbond](https://user-images.githubusercontent.com/32235074/87849590-1943d600-c8ea-11ea-8f6c-f77864e53e3a.jpg)

**Note:** These commands can only be called with an ID if the user calling the command also has read-access to the original message's channel as Melon searches across guilds and channels.

### `!nuke` / `!clear [amt]`

Oftentimes a large number of messages need to be cleared, in which case the `!nuke` and `!clear [amt]` commands are available. `!nuke` will attempt to entirely clear a channel, although this can fail due to ratelimits while `!clear` will recursively go through batches of 1,000 until the supplied number has been cleared. Both commands ignore pinned messages under the assumption that they're being used to refresh chats.

## User Information

### `!avatar [user]`

This command will retrieve a user's avatar, and send it as an image to the channel it was called in. It can be used with `!color` to retrieve the color scheme of a user's avatar, for example. If no user ID is supplied, the bot will fetch the message author's avatar.

### `!info [user]`

As most utility bots do, Melon allows server admins to get a quick overview of their users with the `!info` command. It takes a user ID or mention as the argument, or can be called to get one's own statistics and information. The generated embed will contain information about the time a user joined, the duration of their member status, as well as the roles a user has. Additional information can be fetched by reacting to the message sent by Melon with ✔ which will additionally have Melon scan through recent messages, and report statistics such as word count and average message length.

An example of such an embed:

![Anmerkung 2020-07-18 113948](https://user-images.githubusercontent.com/32235074/87849758-68d6d180-c8eb-11ea-81dd-c27f6d1aec1b.jpg)

### `!color [amt] [tolerance]`

The color command is particularly useful in web-development or other design-related tasks, where one might want to generate a color scheme based on a given image. In its default configuration it returns a palette of 4 colors, which can be changed by entering the `amt` parameter and uses a tolerance of 9. Increasing the tolerance will eliminate a larger amount of similar colors, and return a more contrasting color palette.

If no image is supplied with the command message, Melon will search up to 20 messages made previously in the channel, and use the first image found there.

An example usage of the command:

![Melon by Dan6erbond](https://user-images.githubusercontent.com/32235074/87849402-a71ec180-c8e8-11ea-852e-d4d834889c09.jpg)

### `!rand [options]`

`!rand` is a simple random number generator that rolls 'HEADS' or 'TAILS' in the default configuration but options can be supplied to either offer a number range or a selection of strings. Number ranges must be supplied using the following format:

```
!rand 5-10
```

Any other options are split by spaces and will all be weighted equally:

![Melon by Dan6erbond](https://user-images.githubusercontent.com/32235074/87849460-2b714480-c8e9-11ea-9766-c922fc798617.jpg)

