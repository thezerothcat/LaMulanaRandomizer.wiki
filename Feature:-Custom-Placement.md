Note: This feature is still a work in progress!

By creating a file called custom-placement.txt in the folder where you run the randomizer jar, you can specify some of the item placement for the randomizer.

### Placing Items
> Map (Surface)=Pepper

> Origin Seal=reader.exe

Putting these lines in the file will cause the randomizer to place Pepper as the item you receive for scanning the Map-giving skeleton on the Surface, and will cause you to receive the Glyph Reader from the Origin Seal chest.

> Shop 7 (Graveyard) Item 1=Weights

> Shop 12 Alt (Spring) Item 3=Pistol Ammo

Shop inventories can also be determined. You'll need to indicate the name of the shop and which slot (numbered left to right). Use the name of the subweapon followed by " Ammo" if you want a shop to sell a specific type of subweapon ammo.

### Removing Items
> !Sacred Orb (Gate of Guidance)

will ensure that the Sacred Orb normally found in Gate of Guidance is treated as a removed item.

### Location/Item Names
The randomizer should provide an error message if you use an invalid item or location name. The names used by the randomizer can be found in the following files:
* https://github.com/thezerothcat/LaMulanaRandomizer/blob/master/src/main/resources/lmr/randomizer/all/all_items.txt
* https://github.com/thezerothcat/LaMulanaRandomizer/blob/master/src/main/resources/lmr/randomizer/all/coin_chests.txt
* https://github.com/thezerothcat/LaMulanaRandomizer/blob/master/src/main/resources/lmr/randomizer/all/shop_items.txt

### Setting Interactions
This feature does not yet handle setting interactions. If you place the Holy Grail somewhere and then try to generate a seed that uses the setting to receive it at the start of the game, the seed will not work as intended.