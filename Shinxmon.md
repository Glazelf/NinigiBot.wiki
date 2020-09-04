<a href="url"><img src="https://i.imgur.com/0Gnpp7C.png" height="256" width="512"></a> 
***
# Work in progress
***

## Shinxmon 
These are extra features the bot has that don't require commands.

### Taking care of Shinx
Shinx is your new pet and as his owner you have to take care of him. You can check out his status at any time using `?shinx data`.  
![](https://i.imgur.com/hRHH2LI.png)
1. Nickname: You can change it as you wish using `?shinx nick <nickname>` and change it to a nickname with a limit of 10 characters.
2. Owner: It displays your nickname.
3. Belly: The less, the more hungry Shinx is. You can increase it using `?shinx feed <food>`. Make sure you have bought food! You can see the food available by using the command `?shop food`.
4. Sleep: The less, the more tired Shinx is. When it reaches 0, he will automatically go to sleep and wake up after 4 hours. You can try to force sleep using `?shinx tap`. The higher sleep is, the less likely to work.
5. Friendship: How much Shinx likes you. You can increase it by using `?shinx play`. That will drain some sleep and belly. Be careful, using this command with low energy may not be good for him!
6. The time you met Shinx. 
7. The Item Shinx is holding. Only useful for battles.
8. Shinx level. The higher it is, the better he will perform on battles.
9. It will appear if Shinx is sleeping. During sleep, Shinx will not obey other commands until he wakes up!

### Talking with Shinx
Whenever you are bored, you can type `?shinx` in order to talk with Shinx. Who know what will he say?  
![](https://i.imgur.com/bmnSTYY.png)  

### Getting ready for combat
Shinx performance in battle is determined by how much you take care of him. The better his stats, the more likely he is to win, regardless of his level. Providing you have taken care of that, the next is buying Shinx some equipment.  
![](https://i.imgur.com/ZDBNfIa.png)  
You can find on the shop the equipment you can buy by using `?shop equipment`. There each item comes with a description of their effects. We will cover here the ones that seem less obvious.
* Regeneration: it reduces some damage percentage each turn
* Guard: it protects from a deathblow once.
* Geass: you enter geass mode on turn one.
When you purchase your item, it will permanently be associated to your invetory. You can see all your equipment by using `?show equipment`. When you know what to equip, use `?shinx equip <equipment>`. Now Shinx will use that item on battle!

### The combat
You can challenge someone to a battle by using `?battle <target>`. If the opponent accepts, the battle will start. By doing so, both Shinxes will start an automatic turn based battle, in which damage works like Super Smash Bros series.  
![](https://i.imgur.com/donvfoU.png)  
1. The owner's name. Don't get confused!
2. This will appear if Shinx is on geass mode5
3. The HP. It will be green when if below 50%, yellow between 50% and 75%, red between 75% and 100%, orange between 100% and 200% and finally purple if greater than 200%. As said before, it should not be confused with the main games HP, it works like Smash games. The greater it is, the more likely you are to die from enemies attacks.

#### How moves work
During combat, Shinx will act on his own and select a random move from battle. The only way you can make sure he uses more powerful moves is by raising his level. Thats actually the only thing level does.

Each move has two kind of power. The first one determines how much HP the enemy gains. The second one, increases the chance of deathblow. The higher the level, the better will perform the moves on these aspects.

#### Understanding the stats
Belly, Sleep and Friendship play a big role here. On battle, the cap is unlocked and the can be raised to higher values with equiped items. Each one influences battle in some way:  
* Belly: Increases the first type of damage power when attacking.
* Sleep: Reduces the first type of damage power when received.
* Friendship: Increases the chance of deathblow, in other words, the power of the second type of damage of the move. Appart from that, it increases the chance of entering Geass mode

#### Geass mode
![](https://i.imgur.com/bp6QGbw.png)  
This strange phenomenon occurs when the friendship between a Shinx and his trainer is high enough. With its power, during three turns you power will increase significantly. The more friendship you have with Shinx, the more likely it is to occur. As mentioned earlier, there are some items that can trigger this the first turn in battle. 

### Other features
#### Changing the trainers gender  
![](https://i.imgur.com/UhE4es1.png)  
By default, you will look like Dawn. However, you can change this at any time by using the command `?shinx gender`. That way you can look like Lucas too!
