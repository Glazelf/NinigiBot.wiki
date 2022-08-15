These commands are for raising your own Shinx, check the [Shinxmon page](https://github.com/Glazelf/NinigiBot/wiki/Shinxmon) for more info.
* `/manager`: Manages available trophies in the shop.
  * `manager addshoptrophy`: Adds a trophy to the database.
    * Icon has to be a valid emote.
  * `manager deleteshoptrophy`: Remove a trophy from the database.
    * It will also disappear from people who bought it. 
* `/shop`: Interacts with the shop.
  * `shop seetrophies`: Check available trophies.
    * They rotate each day.
  * `shop buytrophy`: Buys a trophy.
    * Has to be from the list shown in `seetrophies`.
  * `shop asktrophy`: Show the full information about a trophy.
    * Can be either a shop or event trophy. Check [Trophy System](https://github.com/Glazelf/NinigiBot/wiki/Trophies) for more info.
  * `shop trophylist`: Get the full list of trophies, both from shop and events.
  * `shop buyfood`: Buys the requested amount of food in exchange of money.