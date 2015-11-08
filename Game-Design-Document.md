Welcome to the Crisis wiki!

# Crisis Game Design Document
Peter Cho, Crisis

## Objective
The player must maneuver around the arena, avoid enemy attacks, destroy enemies, upgrade their stats, and attempt to survive for as long as possible in order to acquire the most points as they can.


## Mechanics
The player will be on a static arena, with enemies constantly spawning based on a spawning algorithm. The player earns points for staying alive and more points for destroying enemies and picking up drops that give points from the ground. As the game progresses, the player can spend points on a skill tree to upgrade stats or abilities. As higher scores are earned, the player will unlock more types of classes and weapons.

**Health and Shields**

The player will have a shield meter and health meter. Player starts with full shields and health. When the player receives damage, the shields will deplete relative to the damage. Once the shields are down, crisis mode is activated until shields start regenerating. The player can also manually activate crisis mode, which will deplete all of the player's shields instantly. While in crisis mode, if the player receives any damage, the player's health meter will start depleting. Any decrease in health is permanent, and the game is over when the player's health is fully depleted(I may include health drops that give the player some health.. maybe).

**The "Crisis" Mechanic**

Crisis is a state in which the player's stats, firepower, and movement are dramatically increased, with different animations and appearances (super saiyan mode). Crisis mode is achieved naturally when the player's shields deplete (on a relatively short cooldown) for a period of time until shields start regenerating again (this or just a set amount of time??). However, the player can also manually activate crisis mode (also on a cooldown), which deplete the player's shields. This mechanic gives the player more options and a sense of risk and reward. It is risky because, again, the player has relatively low core health. However, the increased firepower from crisis mode will be significant enough to make activating it a valid choice for different situations.

## Technical

**Controls**
Two buttons: one for attack and another for the crisis mode mechanic. The attack button can be held for a charged up attack. To move, drag anywhere else on the screen.

**Scenes**
- Main Menu
    - Settings
    - High Scores
    - Credits
    - Weapon Guidebook(?)
- Level Select
- Gameplay
    - Pause
    - Gameover
    - Skill tree


## Level Design
The level will take up the entire screen and be very clean (the UI icons will be small and dimmed) with a sleek grid design with glowing animations (going for a TRON look). Enemies will always be spawning, but the frequency will increase in waves. Random terrain changes may occur. The walls are untouchable except for teleporters, which will teleport the player to the other end of the screen(like Pacman). May put touchable walls, but I will have to figure out how to fix some problems with rotation due to friction.

#### Difficulty scaling
- As time and points increase
- Enemy stats raised (health, accuracy, speed)
- Different enemies start spawning


## Milestones
#### START: 11/8/15
**so far**:
- basic movement, walls, character, shooting, and wall collision detection finished.

#### WEEK 1: 11/15/15
- bullet collision detection, health and weapon cooldown meters, class infrastructure to accommodate different types of weapons and enemies.
- if time: basic enemy dummy AI

#### WEEK 2: 11/22/15
- basic enemy AI
- playtest for balance
- point system and timer
- basic spawning algorithm
- if time: another type of enemy

#### WEEK 3: 11/29/15
- Second enemy AI
- basic leveling and skill tree system
- refine spawning algo
- if time: start on melee type weapon

#### WEEK 4: 12/6/15
- Third enemy AI
- refine spawning algo and skill tree system
- develop and incorporate a melee class
- start on another class
- balance balance balance

#### WEEK 5: 12/13/15
- Fourth enemy AI
- Finish another player class
- basic difficulty scaling
- begin on crisis mechanic

#### WEEK 6: 12/20/15
- Fifth enemy
- Refine and balance crisis mechanic, skill system, spawning algo, and difficulty scaling
- if time: start on hero and enemy design

#### WEEK 7: 12/27/15
- Finish hero and enemy designs
- level grid design and animations
- start on UI design, font, and attack animations

#### WEEK 8: 1/3/15
- animations for attacking, receiving damage, losing, winning.
- enemy animations
- start on crisis mode assets

#### WEEK 9: 1/10/15
- Main menu animations
- Hero guidebook(?)
- POLISH POLISH POLISH

#### WEEK 10: 1/17/15
- POLISH POLISH POLISH
- BALANCE BALANCE BALANCE
- icon picture, screenshots
- analytics
- game center and facebook integration
- ship asap

#### WEEK 11: 1/24/15
- SHIP SHIP SHIP SHIP SHIP