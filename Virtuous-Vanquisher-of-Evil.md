# Manual for Virtuous Vanquisher of Evil (v1.1)

## FAQ

### Is there multiplayer?

No, singleplayer only.

### Where are my Quality of Life features?!

Well, this game is done with [Pico-8](https://www.lexaloffle.com/pico-8.php). Basically, I decided to remove QoL features to be able to add game stuff (like more items/skills/enemy types.)

### I can't loot!

Your inventory is probably full, you need to remove some items from your inventory first.

1. Go to your mule inventory
2. Go to the saddlebags section and an item you want to remove.
3. Press X and a small delete symbol will appear
4. Press X again and the item will be gone.
5. Try looting the chest again

### How much damage do I do?

All swords, bows and magic does 1 damage. There are 2 exceptions:

1. Sharp swords do 2 damage
2. Ice will only do damage if the enemy is already frozen. (This also applies to ice damage done to you)

### How much damage can I take?

You start with 3 life points. Lose them all and you die.

There are 2 ways to regain life:
 - Have a _Skull_ amulet equipped when losing your last point, you'll then get another 3 life points
 - Kill the last boss

If you have Armor, 1 Armor will save 1 hit. Armor is replenished before each level.

All enemies do 1 damage per attack. _Samael_ (\~level 8 boss) does 2 damage and is the only exception.

### I want to start over!

Ok!

1. Have a -bolt book.
2. Unequip all items except the book
3. Pick the bolt skill and start the game
4. Reset the cart
5. Now you'll have the start sword equipped

From there you can unequip the book and continue playing.

## Items and skills

### Item classes

- _Swords,_ makes _Sword Attack_ active skill available (not on _Useless Swords_)
- _Bows,_ makes _Bow Attack_ active skill available (not on _Useless Bows_)
- _Boots,_ can have prefix and suffix, but have no other bonus
- _Helmets,_ can have prefix and suffix, but have no other bonus
- _Platemails,_ +1 armor (This also applies to _Useless Platemails_)
- _Cloaks,_ +10% movement speed (This also applies to _Useless Cloaks_)
- _Shields,_ +1 armor (This also applies to _Useless Shields_)
- _Books,_ can not have any prefix
- _Amulets,_ can only have the _Skull_ prefix

### Item prefix

- _Knight's,_ +1 armor
- _Feathered,_ +10% speed
- _Dragonscale,_ gain passive skill 'Cannot be burned', does not stack
- _Warming,_ gain passive skill 'Cannot be frozen', does not stack
- _Flaming,_ your active skill will now do fire damage (only on swords and bows)
- _Ice,_ your active skill will now do ice damage (only on swords and bows)
- _Heavy,_ your attack will push smaller enemies away (only on swords)
- _Sharp,_ your attack does 2 damage (only on swords)
- _Skull,_ gain passive skill 'Resurrect' (only on amulets)

### Item suffix

- _of Haste,_ +10% movement speed
- _of Concentration,_ faster attack (-3 Attack Frames)
- _of Phasing,_ gain passive skill 'Phase away on hit'
- _of Firebolt,_ gain active skill 'Firebolt'
- _of Icebolt,_ gain active skill 'Icebolt'

### Skills

There are active skills and passive skills. Active skills you have to assign to a button to use. Passive skills happens automatically, without your input.

#### Active Skills

- _Sword attack_ (all swords except _Useless_ ones) give this skill, it lets you swing your sword
- _Bow attack_ (all bows except _Useless_ ones) give this skill, it lets you fire an arrow with your bow
- _Firebolt/Icebolt,_ summon a bolt and unleash it upon your enemies

#### Passive skills

- _Resurrect,_ this is one of the two only ways to regain life without dying. (The other way is to slay _The Evil_)
- _Phasing,_ if you get hit you will teleport to a nearby random location, this skill stacks so if you have more phasing skills you could potentially get further away
- _Cannot be burned,_ if you get hit with a fire attack you take 1 damage and (e.g. troll casters or firebats) you will lose control until you've stopped burning, but with this skill you will not start to burn, you'll still receive 1 damage though
- _Cannot be frozen,_ if you get hit with an ice attack you take 1 damage and (e.g. demon casters) you will freeze until you've thawed, but with this skill you will not freeze, you'll still receive 1 damage though

## Places and Enemies
There are 4 different areas with distinct enemies and unique parameters for the randomised dungeon layout.

### Troll Cave
Level: 1  
Enemies: Ugly trolls  
Boss: A Giant Troll  

### Abandoned Cellar
Level: ~5  
Enemies: Bats  
Boss: Samael the Fallen  

### Catacombs
Level: ~9  
Enemies: Skeletons  
Boss: The Forgotten King  

### Hell
Level: ~13  
Enemies: Demon Lords and Firebats  
Boss: The Evil  

## Known issues

1. Resetting the cart in any way will empty the saddlebags. This is not a bug, it's a save feature that didn't make it, sorry.
2. Standing on door when clearing level might send you directly to next level (and miss looting those delicious chests, my condolances.)
3. Sometimes the hero fail to spawn (work-around for now is to reset cart, you'll lose your inventory but not equipped items.)
4. Taking longer than 9 minutes on one level will halt the game (or waiting on splash screen or inventory), work-around is to open the cart menu if you plan to leave the game for any extended periods of time.
5. Mobile player can be unpolished on some devices. The sound can be poppy, and there might be a text selection in the upper-left corner. These are issues with the PICO-8 web-player, and because it is still in beta and not breaking it's a no-fix atm.
