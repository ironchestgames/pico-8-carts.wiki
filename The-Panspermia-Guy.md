# Complete manual

This manual contains all there is to know about The Panspermia Guy, _including spoilers._

## Overview

You're trying for highscore. You get points by shooting "seeds" which consists of 4 samples of bio material. Samples are gathered on planets by going down to a planet and picking stuff up.

## Persisted game states

When you close the game some vital things are saved for your next session. Some things are not saved.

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
- Any tool still on the planet

## The ship

![](https://github.com/ironchestgames/pico-8-carts/blob/master/thepanspermiaguy/wiki/ship.png)

### Cryo

- You always start in the cryo chamber at every session
- The only purpose of the cryo (except flavour) is to leave it up to you when you are stuck and can't move forward anymore
- The self-destruct action will end your current adventure, and you will start over from nothing (highscore will be saved though)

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

### Score Tracker

- The last highscore
- Score for the current adventure
- Seeds shot in the current adventure
- Breakdown of the score of the last seed
	+ The first four values shows the score of the sample type
	+ The fifth value is the diversity bonus, which you will get for seeds with 4 different color samples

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

### Engine

- It's what moves you forward to next planet/solar system
- It runs on water
- It costs 1 fuel to travel, both to next planet and to do hyperjump
- If the engine is broken it costs 2 fuel
- You can refuel with water samples, 1 water sample is 1 fuel
- The tank holds 5 fuel
- The fuel level can be seen on the fuel gauge

### Tool storages

- You will find tools on planets sometimes, those can be stored here
- There are two slots for storage
- If you are carrying a tool it will swap with the one in the storage
- If a hostile ship hits a tool storage, the tool will disappear

### Elevator

- Will take you between the ships two floors
- If an elevator door is broken it will randomly not work, you just have to try again, and maybe again and again...

### Shuttle

- Takes you down to the current planet
- Can not be used while the Seed Cannon is firing
- The Shuttle can not break

### Sample storages

- You will find samples of bio material on planets, those samples can be stored here
- One sample per crate
- You can select which sample to store by holding down O/C and pressing the left/right arrow buttons
- You can not swap samples with the sample case
- If a sample storage crate breaks the sample inside it will be lost

### Water Converter

- Converts any sample to water
- You can select which sample to convert by holding down O/C and pressing the left/right arrow buttons
- If the Water Converter breaks it is not usable at all