These commands manage Ninigi's currency or interact with it.
* `balance <targetUser>`: Shows the balance of the specified user.
  * Aliases: `bal`, `money`.
  * If no user is specified, it defaults to yourself.
* `buy <item>`: Buys the specified item from the store.
  * No refunds accepted.
* `coinflip <amount>`: Gambles the amount specified. If you flip heads, you win the specified amount. If you flip tails, you lose the specified amount.
  * Aliases: `cf`, `flip`.
* `leaderboard`: Displays the top 10 users who have the most money in the current server.
  * Aliases: `lb`.
  * `leaderboard global`: Displays the top 10 users who have the most money across all servers.
* `roulette`: Starts a roulette minigame, where you bet money on slots. Payout is 36x the money you invested on that slot. The game will keep restarting automatically untill noone places a bet for 10 seconds.
  * `bet <amount>, <slots>`: Bets the specified amount of money on every specified number.
    * Example: `bet 10, 1-4 6 9`. This will bet 10 money on slots 1, 2, 3, 4, 6 and 9.
    * Only works when a roulette is ongoing.
    * You will need the amount you specified multiplied by the amount of slots you specified, not just the amount you specified unless you bet on only one number.
* `rps <choice> <amount>`: Play Rock Paper Scissor against the bot.
* `shop`: Displays the items available to buy from the store.
  * Aliases: `store`.
* `transfer <number> <userTag>`: Transfer the specified amount of money from the author to the specified user.
  * Aliases: `give`.
  * Action is not reversible.
* `use <itemName>`: Uses an item from your inventory.

### Games
* `pokemon <pokemonName>`: Displays information about a Pokémon.
  * Aliases: `pkmn`, `pkm`.
  * `pokemon ability <abilityName>`: Displays information about an ability.
  * `pokemon item <itemName>`: Displays information about an item.
  * `pokemon move <moveName>`: Displays information about a move.