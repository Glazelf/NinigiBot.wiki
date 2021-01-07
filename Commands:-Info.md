These commands return (or create) some kind of (hopefully usefull) information.
* `avatar <targetUser>`: Returns the avatar of the targeted user.
  * Aliases: `avi`, `pfp`.
  * You can either tag the target or provide their userID.
* `botinfo`: Returns information about the bot.
  * Aliases: `bot`, `info`.
* `convert <type> <number>`: Converts systems associated to the USA to other, more commonly used ones.
  * Aliases: `conv`.
  * Converts Fahrenheit to Celsius.
  * Converts feet to meters.
  * Converts lbs to kilos.
* `help`: Returns some helpful information about the bot.
  * Might beautify it later to present the commands in Discord in a nice embed, but for now I prefer linking to this page since it supports markdown, has no character limit and doesn't take a commit to each seperate file to change.
* `inventory`: Lists the items the user has.
  * Aliases: `inv`, `items`.
* `ping`: Returns a placeholder message, then edits it with the ping.
  * Aliases: `pong`.
* `roleinfo`: Returns information about the role. Provide role by either name or ID.
* `serverinfo`: Returns information about the server. Provide server by ID. Defaults to the server the message was sent in.
  * Aliases: `server`, `guild`, `guildinfo`.
* `starlimit`: Returns the amount of ⭐ reactions a message needs to appear on #starboard.
  * Aliases: `sl`.
* `sysbot`: Returns online checks about the various sysbots in the home server.
  * Aliases: `sb`.
  * Only works in the home server, as this is the only server that has these sysbots.
* `userinfo <targetUser>`: Returns information about the target user.
  * Aliases: `user`, `profile`.
  * User can be specified by either tagging them or providing their userID.
  * If no target is specified, will return information about the user instead.
  * Displays the balance of the user. Read Shinx Store for more information.