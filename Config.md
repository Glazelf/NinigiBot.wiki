In order to run the bot, you will need to create a file called `config.json` in the same folder as `bot.js`. 
This config file requires the following fields:  
`{`  
  `"botAccount": "",`  
  `"botChannelID": "",`  
  `"botID": "",`  
  `"botName": "",`  
  `"botServerID": "",`  
  `"token": "",`  
  `"lackPerms": "",`  
  `"ownerAccount": "",`  
  `"ownerID": "",`  
  `"ownerName": "",`  
  `"prefix": "",`  
  `"sysbotID": ""`  
`}`  

### Fields
* `botAccount`: The tag of the bot.
  * Example: `Ninigi#2721`
* `botChannelID`: The ID of the channel your bot will be most used in, limits a few commands to that channel.
  * Example: `614979959156375567`
* `botID`: ID of the bot account.
  * Example: `592760951103684618`
* `botName`: Account name of the bot.
  * Example: `Ninigi`
* `botServerID`: The ID of the server your bot will be most used in, limits a few commands to this server.
  * Example: `549214833858576395`
  * The commands this limits are mostly useless outside of _my_ server, so don't worry about it too much, this bot was created for my own comfort first and foremost and global use is not often taken into account.
* `token`: Bot login token.
  * You can request this by creating an application at the [Discord Developer Portal](https://discord.com/developers/applications).
* `lackPerms`: String to return when a user lacks permissions to use a command.
  * Example: `> You do not have the required permissions to do this.`
  * Should convert this to a global variable in the future.
* `ownerAccount`: Tag of the account that owns the bot.
  * Example: `Glaze#6669`
* `ownerID`: ID of the owner.
  * Example: `232875725898645504`
* `ownerName`: Name of the owner.
  * Example: `Glaze`
* `prefix`: Prefix of the bot.
  * Example: `?`
* `SysbotID`: ID of another of my bots lol