# Complete manual

This manual contains all there is to know about The Panspermia Guy, _including spoilers._

## Overview

You're trying for highscore. You get points by shooting "seeds" which consists of 4 samples of bio material. Samples are gathered on planets by going down to a planet and picking up stuff.

## Persisted game states

When you close the game some vital things are saved for your next session.

Persisted:
- Last highscore
- Current score
- Current seed count
- Last seed score breakdown
- Tools carried
- Tools in storage
- Samples in sample case
- Samples in sample storage
- What on the ship is broken
- If the spider-droids are friendly or not

Not persisted:
- Current planet or current solar system, you will wake up in cryo at the start of the session
- Any tool or sample still on the planet

## The ship

![](https://github.com/ironchestgames/pico-8-carts/blob/master/thepanspermiaguy/wiki/ship.png)

### Cryo

- You always start in the cryo chamber at every session
- The only purpose of the cryo (except flavour) is to leave it up to you when you are stuck and can't move forward anymore
- The self-destruct action will end your current adventure, and you will start over from nothing (highscore will be saved though)
- Can not break

### Navigation "NAVCOM"

* You can only go forward to next planet/solar system, never backwards (if you forgot something on a planet then it's gone forever)
* You can not move the guy while traveling
* Traveling is either flying to next planet, or a hyperjump to next solar system.
* If you made some alien angry and they are shooting at you, they will follow you within the system only. If you hyperjump they can't follow.
* The screen will tell you if there's something special on the current planet, it's either _surface anomaly_ or _distress signal._
* The panel have 2 lights that you can see without standing at the navigation:
	- Right
		+ Will be steady green if your next navigation is a hyperjump
		+ Will be steady red if you are out of fuel
	- Left
		+ Will blink green if the current planet has either surface anomaly or distress signal
		+ Will blink red if there is a hostile ship nearby
* If it breaks:
	- The panel will stop working
	- Instead of showing surface anomaly or distress signals it will just show "system unstable"
	- It will randomly reboot (the reboot can be sped up by pressing O/C)

### Score Tracker

- Shows last highscore
- Shows score for the current adventure
- Shows seeds shot in the current adventure
- Shows breakdown of the score of the last seed
	+ The first four values shows the score of the sample type
	+ The fifth value is the diversity bonus, which you will get for seeds with 4 different color samples
- If it breaks: it will no longer show the score breakdown of the last seed

### Seed Cannon

- Put in four samples to form a seed, then you can shoot the seed for points
- You can select which sample to put in by holding down O/C and pressing the left/right arrow buttons
- The seed will take a few seconds to be shot, in the meantime it will blink red in the room
- A sample that has been put in the Seed Cannon can not be taken out
- How the seeds are scored:
	+ 1 point per water sample
	+ 2 points per grey, beige, orange, and dark orange sample
	+ 8 points per red blood
	+ 12 points per green blood
	+ 12 points per white blood
	+ 12 points in diversity bonus (blue) if the four samples are all different colors
- If it breaks: it will randomly misfire in which case you will have to fire it again (no seed is ever lost)

### Engine

- It's what moves you forward to next planet/solar system
- It runs on water
- It costs 1 fuel to travel, both to next planet and to do hyperjump
- You can refuel with water samples, 1 water sample is 1 fuel
- The tank holds 5 fuel
- The fuel level can be seen on the fuel gauge
- A red warning indicator will light up above the fuel gauge when you only have 1 fuel left
- If it breaks: traveling will cost 2 fuel instead of 1

### Tool storages

- You will find tools on planets sometimes, those can be stored here
- There are two slots for storage
- If you are carrying a tool it will swap with the one in the storage
- If it breaks: the storage itself can not break, but if hit and there is a tool inside the tool will disappear

### Elevator

- Will take you between the ships two floors
- If it breaks: it will randomly not work, you just have to try again, and maybe again and again...

### Shuttle

- Takes you down to the current planet
- Can not be used while the Seed Cannon is firing
- The Shuttle can not break

### Sample storages

- You will find samples of bio material on planets, those samples can be stored here
- One sample per crate
- You can select which sample to store by holding down O/C and pressing the left/right arrow buttons
- You can not swap samples with the sample case
- If it breaks: sample inside it will be lost, and the storage will not be usable

### Water Converter

- Converts any sample to water
- You can select which sample to convert by holding down O/C and pressing the left/right arrow buttons
- If it breaks: you can not use it

## Planets

### Movement on Planets

- Use your arrow keys to move around
- Use O/C to do actions, like taking samples etc.
- If there are no actions nearby O/C will instead show the sample case
- If you hold down X while moving you will sprint, but can only do so for a little while until you start wheezing. You slob, you
- You can move through anything while walking, but you will collide with things while running, which makes you go "ow" and if you are hunted you risk being eaten
- You can not walk on lava

### Uninhabited Planets

- You can go down to planets in your Shuttle
- Planets have the probability to have bio material on them which you can take samples to make the seeds
- Flora and fauna will be random, but based off of your score. The sliding range is 0-400 points, the higher your score - the higher the chances are that planets will contain flora with samples. But also: the higher your score - the more beasts.
- Green planets have a higher probability of being lush
- Planet type is procedurally generated, so you will probably never see the same type of planet (flora, fauna, colors, layout) ever again.
- There are three different kinds of event that sometimes can happen on uninhabited planets:
	+ Surface Anomaly - An old ruin with some artefact (tool)
	+ Distress Signal - Always a ship wreck from either Martians or Tauriens. It will always be blood to be sampled next to it, and there is a probability that you will find a tool next to it as well
	+ Alien Scout - Distinguished by a ship in orbit. It's either a Martian or a Taurien. If you do not do as they say they will shoot your ship and hunt you within the solar system. They have a task for you to do:
		* Martians: Trade water for green sample. You just walk up to them and press "Trade" with a water sample in your sample case.
		* Tauriens: Help them hunt. Do this by leading a beast close to them, they will proceed to shoot the beast. You can take the blood sample that's left behind.

Beasts, will always try to eat you if you're getting too close:
![](https://github.com/ironchestgames/pico-8-carts/blob/master/thepanspermiaguy/wiki/beasts.png)
- Ducksnakes: slow, low vision
- Batbirds: slow, low vision
- Catbears: half-slow, half-low vision
- Nosebulls: slow, very low vision
- Big Spider: half-slow, low vision
- Slimeblob: very slow, very good vision
- Ghost Gnawers: fast, good vision
- Fire Gnawers: fast, good vision
- Rabbits: half-slow and good vision, is the only beast that will not hunt you but rather flee
- Spider-Droids: ultra fast, ultra good vision, is only found on Spider-Droid planets or if they come down to a planet to hunt you.

### Alien planets

**Martians**

![](https://github.com/ironchestgames/pico-8-carts/blob/master/thepanspermiaguy/wiki/martianworld.png)

There will always be a Martian scout to trade water with. There will be skulls and ribs to sample. The surface is beige.

**Tauriens**

![](https://github.com/ironchestgames/pico-8-carts/blob/master/thepanspermiaguy/wiki/taurienworld.png)

There will always be a Taurien scout to help hunt, and there will always be at least one beast. Sometimes that beast is a rabbit, which is the only beast that is running away from you. In that case you need to chase it towards the Taurien scout instead. There will be skulls and ribs to sample. The surface is brownish.

**Spider-Droids**

![](https://github.com/ironchestgames/pico-8-carts/blob/master/thepanspermiaguy/wiki/droidworld.png)

There will be max 12 Spider-Droids. There will always be a Talisman pillar. There will always be a hostile Spider-Droid ship show up and shot at you. The surface is lilac.

## Tools

Tip: If you are carrying a tool on a planet you can not pick up or swap another tool, you have to first put down the tool to be able to pick up something else.

### The Drill
- Set it off and it will drill down and in a few seconds pop up with a small water hole formed
- Excellent choice in the start of things

### The Trap
- Set it and lure beasts into it (or anything really) to have it swiftly wrap its sharp jaws around its prey and kill it
- Leaves a pool of blood to be sampled
- Watch out, if you run on it you will trap yourself and die
- Can not be picked up after it has been armed, so make sure there is something to trap on the planet first

### The Deterrer
- Set it and watch all those scary beasts flee away from the annoying sound
- While they are fleeing they will not attack you, no matter how close you are

### Spare part
- Repair your ship's broken equipment.

### Spider-Droid Talisman
- Take it down to a Spider-Droid planet and put it on the special pillar
- The Spider-Droids will become friendly and thank you, and they will never hunt you again (unless you kill one of them.)

## Aliens

### Spider-Droids

- They hate life
- Will come in a hostile ship a few seconds after you have shot a seed
- They will follow you down to planets while they are hunting you. The will land a scout ship and run very fast to get you. You can trap them, which will give you the uncommon white sample and they will not land another scout on that planet while you are down there. As soon as you go up to your ship all that resets and they will hunt you down to planets again.
- If you put the Spider-Droid Talisman on the Talisman Pillar on a Spider-Droid Planet they will stop hating life. They will stop hunting you

### Martians

- They have an imperialistic way of destroying the water sources wherever they go
- If you find one of their scouts you can trade them a water sample to get a green sample

### Tauriens

- They love big industries and to hunt and kill
- If you find one of their scouts you can help them hunt a beast by luring it close to the scout which will then shoot the beast and thank you, a bit sarcastically

## Tips

- Only shoot seeds when you can hyperjump
- The Deterrer helps tremendously in the end-game when all planets have many beasts
- If you are being attacked and you have something you really want to have in a storage, pick it up. It can't be destroyed while you have it picked up
- The trap is really hard to do while in a stressed situation, you will likely run into it and die 
- In the beginning it's usually good to just send seeds without diversity bonus just to get a few points in. It helps with probabilities of more samples available in next solar systems.
- In the beginning it's usually good to not put samples into the Seed Cannon unless you are sure you have enough fuel. It can get so bad you need to convert a green sample
- 

## Links
- <https://www.lexaloffle.com/bbs/?pid=123425> Pico-8 forum release post
- <https://ironchestgames.itch.io/the-panspermia-guy>