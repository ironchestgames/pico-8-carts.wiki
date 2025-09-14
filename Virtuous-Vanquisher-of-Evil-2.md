This is a wiki for the game Virtuous Vanquisher of Evil 2, made by Ironchest Games.

# Welcome

You are needed to become a Virtuous Vanquisher of Evil (again)! The evil spreads across the land, and you are the only one that can vanquish it.

# Notes on this wiki

When you see any of these icons, they mean buttons:

- ⬅️ - left
- ➡️ - right
- ⬆️ - up
- ⬇️ - down
- ❎ - x (pico-8 'X')
- 🅾️ - z/c (pico-8 'O')
- ↩️ - enter (pico-8 'pause')

# PICO-8, why the game is so small

(TBD)

# How to play

(TBD)

# Game mechanics and systems

If you want to get better at the game and vanquish evil virtuously over many iterations, you'll need to understand the important parts described below.

The game is fully beatable without this knowledge. If you think it is fun to figure out stuff on your own I suggest you skip reading further and just play. If you want to delve a little deeper to rank up those stars, head on and we'll get into the inner workings!

## World structure

This is how the worlds are connected, and where you travel to when traveling forwards.

House -> Ice Orc Forest -> Troll Woods -> Jungle Cellars -> Skelly Catacombs -> Demon Dungeons -> (back to House with +1 star)

Each world has three levels:

1. Normal amount of enemies (1 item drop)
2. Larger amount of enemies (2 item drops)
3. World boss with even larger amount of enemies (1 item drop + 1 world boss item drop)

## Warping (traveling)

There is one warpstone on every level. It activates when there are no enemies on the level. You can travel either forward ➡️ or backwards ⬅️ (except at the house, there you can only travel forward).

### Traveling forward

When traveling forward you always get to the next, often harder, level (as shown in the diagram on [World Structure](#world-structure)).

This also saves the new place where the warpstone at the house will warp you to. Traveling forward cannot be undone.

When you choose to travel forward from the warpstone next to your house, you will arrive at the first level of the last world you were in.

### Traveling backwards

When traveling backwards you always go back to your house.

The world you where on is always saved automatically. _Note that only the world is saved,_ not the particular level of the world. Traveling forward from the house will always only get you to the first level of that saved world.

## Damage and Dying

The vanquisher has a certain value of health. There is no way to increase the maximum health in the game.

When being hit and affected by afflictions, the visible area around the vanquisher will change in size. This visible area is directly correlated with the vanquishers current health. If the size ever shrinks to nothing, you are dead and a skull will appear to indicate this. Until you see the skull you are still alive.

When you die (yes, you will die) you start over at your house. The world you were on is saved automatically. When you travel forward again you will start at the first level of the last world you were in.

Yes, dying is just a morbid way to traveling back to your house.

## Stars

After you have vanquished the last evil and you use the warpstone to travel, it will let you travel backwards - back to your house, but also forward - to get a star. Traveling forward also lands you back at your house, but with increased difficulty. This will be instantly visible by the new enemy type in the first level.

Even though there are only so many places to show the stars in the pause menu, you can have many stars. Each star increases the number of enemies per level, and also the chance of epic item drops.

## The pause menu

Pressing pause/enter ↩️ will open the pause menu.

### Button icons

There are three different button icons:

- 🅾️ - Sword attack
- ❎ - Bow attack
- 🅾️+❎ - Staff attack

These are always shown under the corresponding weapon. They can also show up below other items, if that item shares the skill for that weapon. This will then give that weapon an increased skill level for that attack.

## Items

Items are the core of character development in the game. Items also enable which skills the vanquisher can use.

### Item types

There are sixteen item types in the game. The vanquisher can only equip one item per item type at any single time.

For example, picking up a newly found sword will drop the old sword.

Three of the item types are special. They dictate which skills are used for attacks:

- Sword - the 🅾️ button. Tap to attack.
- Bow - the ❎ button. Press and hold to draw the bow harder. When the button is released an arrow will fly in the direction the vanquisher is facing. The longer the hold/draw was, the longer the arrow will fly.
- Staff - both 🅾️+❎ together. Press and hold for a continuous attack, and some have an effect on releasing. Some skills have a marker that can be moved with ⬅️➡️⬆️⬇️. Costs a small amount of health to keep attacking.

#### Appearance

Apart from the three weapons: Sword, Bow, and Staff, these items also change the appearance of the vanquisher, but have no special effect other than just looking cool:

- Shield
- Helmet
- Cape
- Armor
- Boots

If the vanquisher equips at least one item with the passive skill of stealth this will also affect the vanquisher's appearance. If the vanquisher is not in any enemies range of sight, the appearance will be as "cloaked", signified by a dark blue color.

### World boss items

There are five special boss items that can only be dropped by a specific boss.

- Orb - Ice Orc Shaman
- Skull - Troll Champion
- Talisman - Damned Druid
- Crown - Forgotten Queen
- Demon's Eye - The Evil

One way to get a specific boss item with a specific skill is to farm it. To do that, you go to the world where the boss is, kill the boss, and then travel back to the house. Then repeat to clear the three levels and kill the boss again until you find a boss item you want.

### Epic items

After getting your first star, there's a chance any item that drops will be an epic item. These items have a different graphics, and most importantly add two skill levels instead of just one.

## Skills

There is no hidden effect from items; all skills you have are visible in the pause menu. The ones that have the button icons below them are the ones that are active for that attack (sword / bow / staff).

Active skills have a dark red background. If they don't have a skill button below them, they do not have any effect on the vanquisher's attacks.

Passive skills have a dark blue background. They always have an effect on the vanquisher. Some are specific to certain attacks (arrow wall bouncing is only for the bow attack and will thus show the ❎ icon below it).

### Active skills

Active skills are performed when pressing buttons, (as opposed to passive skills that are always on.)

#### Basic attack

Affliction: Bruise

#### Ice wall

Affliction: Freeze

Effect: Will spawn ice walls that also has some minor block effect of missiles and attacks.

Scaling: Increased ice wall count, and increased duration before ice wall melts away.

#### Fire fissure

Affliction: Burn

Effect: Will spawn fissures of fire that will burn for a set amount of time. Enemies touching the fire will start burning.

Scaling: Fissures are bigger and open longer.

#### Lightning

Affliction: Stun

Effect: Will spawn lightning strikes in a random places.

Scaling: Increased lightning strike count.

#### Vine spikes

Affliction: Envenom (alt. Poison)

Effect: Will spawn spikes that envenom enemies, and pull them closer.

Scaling: Increased spike count, and spikes will be up for longer.

#### Deflection bubbles

Affliction: None

Effect: Will spawn bubbles that deflect missiles back to the origin (missiles are basically attacks with a speed.) Enemies caught inside a bubble cannot move.

Scaling: Increased size of the bubbles.

#### Teleportation

Affliction: None

Effect: Will teleport the vanquisher to another position in the level.

Scaling:

- Sword - Chance of teleporting on swing
- Bow - Decreased drawing speed (need to hold ❎ shorter amount of time to go further.)
- Staff - Increased speed of the target marker position

### Passive skills

Passive skills change the way the game works in some rule-bending ways. You don't need to do anything special other than equipping, they are always on.

#### Haste

Effect: Increased speed of movement.

Scaling: More increased speed of movement.

#### Health potion

Effect: Spawns health potions on the level. Picking up a health potion removes any affliction.

Scaling: Increased number of health potions spawned.

#### Sword mastery

Effect: Duplicates the sword attack in the direction of the attack.

Scaling: Increased number of duplication.

#### Stealth

Effect: Enemies sight range is decreased. This is signified by the vanquisher appearance changing to a single dark color when not in any enemy's range of sight.

Scaling: More decreased sight range of enemies.

#### Arrow bounce

Effect: Arrows bounce on level.

Scaling: One extra bounce per skill level.

#### Arrow wall phasing

Effect: Arrows travel through walls.

Scaling: Increased travel distance of arrows.

## Afflictions

There are six afflictions in the game. Afflictions are the only way to die in the game. You can only be affected by one affliction at a time. If you have one affliction and get hit with another one, the last affliction replaces the older one.

Afflictions are the same for the vanquisher as it is for enemies.

### Bruised

The most basic affliction. There's no downside apart from the shrunk visible area. It heals slowly with time.

### Frozen

You can't move. You need to attack 🅾️/❎ to heal from it.

### Stunned

You walk slower. You need to lean on to something to heal from it (move ⬅️➡️⬆️⬇️ into something on the map)

### Envenomed

You walk slower. The venom kills you slowly when you move; you need to stand still to heal from it.

### Confused

Your movement is reversed. You need to move ⬅️➡️⬆️⬇️ to heal from it.

### Burning

Slowly kills you if you are standing still. You need to move ⬅️➡️⬆️⬇️ to heal from it.

### Knockback

While not an affliction, some enemies' attacks have a knockback effect. This will set the vanquisher back some distance. There is no way in the game to prevent this other than avoiding getting hit.

## Enemies

All enemies have at least one attack they can perform. Bosses have more than one attack that they cycle through.

Enemy health works the same as the vanquishers health. They will try to heal from afflictions in the same way (moving when on fire, standing still when envenomed, etc.) There is one important difference: a bleeding enemy never heals up to more than half its full life. The bleeding works as a checkpoint, to not have to kill the enemies one by one.

If an enemy has an affliction it will try to avoid the player to heal. (You can chase envenomed enemies, they will move until they die.) If the vanquisher still comes to close, an afflicted enemy will try to attack.

Non-afflicted enemies mainly make decisions based on the following three parameters:

### Sight range

The range at which the enemy is able to spot the vanquisher.

If the vanquisher is within sight range, but not in attack range - the enemy will try to move toward the vanquisher. If the vanquisher moves out of sight the enemy still proceeds to move where the vanquisher was last seen.

### Attack range

The range at which the enemy decides to attack the vanquisher.

If the vanquisher is within attack range, but not in fleeing range, then the enemy will start an attack toward the vanquisher.

### Fleeing range

The range at which the enemy decides to run away from the vanquisher.

If the vanquisher is within the fleeing range, and the enemy is not attacking, then the enemy will try to run away from the vanquisher. If this is not possible, it will default to attacking.
