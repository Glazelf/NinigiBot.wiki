In order to run the bot, you will need to create a file called `config.json` in the same folder as `bot.js`. 
This config file requires the following fields:  
`{`  
  `"botServerID": "",`  
  `"devChannelID": "",`  
  `"giphy": "",`  
  `"ownerID": "",`  
  `"token": ""`  
`}`  

You will also need to create an empty database with the correct fields. Luckily, this can be done by running the following command in the root folder of the repository:  
* `node dbInit.js`
  * You may need to run this again as the database updates. This should not erase userspecific information, only store data etc.

After filling in the config.json fields and creating a database, you can start the bot by running the following command in the root folder of the repository:  
* `node bot.js`

### Fields config.json
* `botServerID`: The ID of the server your bot will be most used in, limits a few commands to this server.
  * Example: `549214833858576395`
  * The commands this limits are mostly useless outside of _my_ server, so don't worry about it too much, this bot was created for my own comfort first and foremost and global use is not often taken into account.
* `devChannelID`: Development channel of your bot. DMs and error reports go here.
* `giphy`: Giphy token, used in a few random gif searches.
* `ownerID`: ID of the person hosting the bot, grants access to owner only commands.
* `token`: Bot login token.
  * You can request this by creating an application at the [Discord Developer Portal](https://discord.com/developers/applications).
  * After creating it the token can be found [here](https://i.imgur.com/yjK6wPk.png).


If you still seek more customization, you can look into editing the globalVars, found at the bottom of `ready.js`. Though these are planned to be changable per server in the future, so the benefit of hardcoding them yourself should be minimal.
