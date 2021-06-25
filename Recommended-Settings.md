# Commonly-used settings strings
## Fast seeds, beginner-friendly logic
2.22.0-3f45fa7f-a2a766-0-0-0-301-1-0-0-0
* If you want random weapons, turn that on under Items/Shops
* If you don't want to recite mantras, check Gameplay changes to turn on Alternate Mother Ankh

***
# Items/Shops tab
Settings for starting items, and whether or not to shuffle some specific types of items.
## Specific Items
### Fast Seeds/beginner-friendly
* Starting with Holy Grail allows warping, and mirai.exe enables warping to backsides. This can save a lot of walking time.
* Starting with TextTrax is helpful for recording shop contents and prices.
* Hermes' Boots is a nice starting option if you want to go fast or want to guarantee you'll find them.

### Random Grail
If you choose to leave Holy Grail (or mirai.exe) random, you might want to bring Hermes' Boots for faster walking, Bronze Mirror so you can use backside doors, or even Isis' Pendant for healing or item fairies.

### Accessible with no items
This option tends to slow down seed generation and is typically not recommended. It may wind up getting reworked or removed in a future release.

## Starting weapon options

### Subweapons
* If you haven't applied the [exe patch](https://github.com/thezerothcat/LaMulanaRandomizer/wiki/Exe-Patches), enabling subweapon start is not recommended.
* It's recommended to start with Holy Grail so you can warp back to the starting area, where you're guaranteed a shop with (0-cost) ammo for your starting weapon.
* Subweapon start can be challenging in general, since they all have limited ammo and may have some other drawbacks such as low damage or difficulty breaking pots.
* If you're looking to play subweapon-only, you'll want to remove Main Weapons in the Removed items tab.

## Shop Randomization
_All items_ is the recommended setting here. Unique items only is rarely used, and probably not as thoroughly tested. It may eventually be removed.

## Provocative Bathing Suit randomization
* Stick with Not randomized if you don't want to see Lemeza in a swimsuit.
* Don't select Random unless you're prepared to do Hell Temple for a potentially required item.

## Randomize coin chests
Most people turn this on. Check out the [La-Mulana remake wiki](https://lamulana-remake.fandom.com/wiki/Coin_Chest_Locations) for a list of coin chest locations if you need them.

## Randomize trap items
* This randomizes the fake Ankh Jewel in Twin Labyrinths, the fake Sacred Orb in Inferno Cavern, the empty chest at the bottom of Graveyard of the Giants, and the exploding chest in Gate of Illusion.
* The exploding chest is guaranteed to be a random chest, does not glow, and will explode if opened.
* The other three items can be chests or free-floating items (behind weapon cases), and will spawn bats when you try to collect them.

## Randomize escape chest
* This puts a very large money chest into the shuffle, but it also puts a non-required item into the escape chest.
* Depending on your logic settings, you could lose a valuable item such as Axe, Flail Whip, Hermes' Boots, or even mirai.exe.

## Randomize cursed chests
This just shuffles the 4 cursed chests so they can be on any chest in the game.

## Randomize Dracuet's shop
Only enable this if you're prepared to check the Hell Temple shop for required items.

## Randomize NPC/shop doors
With this on, Little Brother might decide to set up shop in Xelpud's tent, or you might find Philosopher Fobos in Palenque's room. This setting is a bit more complicated; [this page](https://github.com/thezerothcat/LaMulanaRandomizer/wiki/Feature:-Random-NPC-and-shop-doors) has details.

## Randomize seals
Every seal in the game is shuffled independently. This means it's not guaranteed that all four seals will be required for the Mother ankh.

# Locations tab
Settings to change the way you navigate through the ruins.
* Randomize non-boss doors and Randomize one-way transitions allows a lot more variety. The option to leave them disabled may eventually be removed.
* Some starting locations may only be available with with random transitions, due to limitations with the original layout.

# Randomization logic tab
Probably one of the most important tabs to look at. Preferred logic tends to vary quite a bit.

## Damage-boost logic
Turn them on if you don't mind this sort of thing. There's a page with [more detailed information about damage-boost logic](https://github.com/thezerothcat/LaMulanaRandomizer/wiki/Setting:-Damage-boosting).
## Glitch logic
Turn them on if you don't mind this sort of thing. There's a page with [more detailed information about glitch logic](https://github.com/thezerothcat/LaMulanaRandomizer/wiki/Setting:-Glitches).

## Require Ice Cape for swimming through lava
* This one's really up to personal preference. Both options are well supported.
* Turning it on can slow generation a bit since it forces Ice Cape before Viy.

## Require Flare Gun for Chamber of Extinction
* This one's really up to personal preference. Both options are well supported.
* Turning it on can slow generation a bit since it forces Flare Gun before doing anything in Chamber of Extinction except for unlocking the Bronze Mirror block.
* Leaving it off can make things challenging if any sort of enemy randomization is in effect.

## Key Fairy chests/doors expect miracle + mekuri
* Turn this on unless you want the randomizer to expect you to reroll for a 5% key fairy as part of logic.
* The setting doesn't prevent you from trying your luck with the fairies; only the seed generation logic is affected.

## Include subweapon-only boss logic
Turn it on if you're prepared to fight bosses using only subweapons.

## Boss Logic
Recommendation: Easier, unless you're looking for a challenge or want to speed up generation.

### Easier
This generally tries to keep combat logic reasonable, based on requests/suggestions from the La-Mulana community.

### Harder
* Combat logic has only the bare minimum requirements.
* Unless you also play with random removed items, you're likely to wind up with more than minimal equipment most of the time, even with this enabled.
* Faster seed generation than Easier logic.

## Require all items to be accessible
This setting is not recommended. It makes seed generation significantly slower, and there are other settings to ensure you won't be under-equipped.

# Appearance tab
This is all personal preference.
## All chests use coin chest graphics
* Turn it on if you don't want to know whether you'll get coins or items before opening a chest.
* Graphics mods can be used if you don't like the basic coin chest appearance.
## Random item and chest graphics
* Chest graphics are randomized instead of based on their contents.
* Some items may have a different appearance until you collect them.
## Disable screenshake effect during the escape sequence
* Turn it on if you don't like the screenshake or are concerned about long escape sequences

# Gameplay changes tab
Changes to how the game works.
## Convenience changes
All of these are generally recommended.
## Alternate Mother Ankh
Turn this on if you'd rather find a 9th Ankh Jewel than recite the 8 mantras required to empower your Key Sword.
## Hard Mode activates automatically at the start
* Turn this on if you want to play on hardmode.
* The randomizer will consider hardmode requirements for combat logic with this enabled.
* This skips the requirement of finding Mausoleum of the Giants and reading the tablet to turn on hardmode.
# Removed items tab
Remove specific or random items.
## Map
Replaces maps with 10 coins (random chance, for chests only) or a weight.
## Main Weapons
Forces a subweapon-only playthrough. All subweapons cost 0g to refill ammo, and specific ones may be required for some bosses.
## Spaulder
Replaces Spaulder, for those who dislike its effects.

## Number of random items to remove
This is for removing random items. It won't remove anything that's required, but those requirements may vary depending on your other settings.