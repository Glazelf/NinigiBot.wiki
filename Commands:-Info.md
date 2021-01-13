These commands return (or create) some kind of (hopefully usefull) information.
* `?avatar (<targetUser>)`: Returns the avatar of the targeted user.
  * Aliases: `avi`, `pfp`.
  * You can either tag the target or provide their userID.
* `?botinfo`: Returns information about the bot.
  * Aliases: `bot`, `info`.
* `?convert <type> <number>`: Converts systems associated to the USA to other, more commonly used ones.
  * Aliases: `conv`.
  * Converts Fahrenheit to Celsius.
  * Converts feet to meters.
  * Converts lbs to kilos.
* `?help`: Returns some helpful information about the bot.
  * Might beautify it later to present the commands in Discord in a nice embed, but for now I prefer linking to this page since it supports markdown, has no character limit and doesn't take a commit to each seperate file to change.
* `?inventory`: Lists the items the user has.
  * Aliases: `inv`, `items`.
* `?ping`: Returns a placeholder message, then edits it with the ping.
  * Aliases: `pong`.
* `?roleinfo <role>`: Returns information about the role. Provide role by either name or ID. Purposely doesn't work by pinging a role.
* `?serverinfo (<server>)`: Returns information about the server.
  * Aliases: `server`, `guild`, `guildinfo`.
  * A server ID can be provided if you want to see the info of a different server. Note however that Ninigi also has to be in that server and that it has to be on the same shard.
* `?userinfo (<targetUser>)`: Returns information about the target user.
  * Aliases: `user`, `profile`.
  * User can be specified by either tagging them or providing their userID.
  * If no target is specified, will return information about the user instead.
  * Displays the balance of the user. Read Shinx Store for more information.