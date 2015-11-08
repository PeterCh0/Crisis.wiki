Welcome to the Crisis wiki!

# Crisis Game Design Document

## Objective
The player must maneuver around the arena, avoid enemy attacks, destroy enemies, upgrade their stats, and attempt to survive for as long as possible in order to acquire the most points as they can.

## Mechanics
The player will be on a static arena, with enemies constantly spawning based on a spawning algorithm. The player earns points for staying alive and more points for destroying enemies and picking up drops that give points from the ground. As game progresses, there will be skill tree to spend points to upgrade stats or abilities. As higher scores are earned, the player will unlock more types of classes and weapons.

## Technical
### Controls
Two buttons: one for attack and another for the crisis mode mechanic. The attack button can be held for a charged up attack. To move, drag anywhere else on the screen.
### Scenes
-Main Menu
    -Settings
    -High Scores
    -Credits
    -Weapon Guidebook(?)
-Level Select
-Gameplay
    -Pause
    -Gameover
    -Skill tree

## Level Design
The level will take up the entire screen and be very clean (the UI icons will be small and dimmed) with a sleek grid design with glowing animations (going for a TRON look). Enemies will always be spawning, but the frequency will increase in waves. Random terrain changes may occur. The walls are untouchable except for teleporters, which will teleport the player to the other end of the screen(like Pacman). May put touchable walls, but I will have to figure out how to fix some problems with rotation due to friction.

## Difficulty scaling
-As time and points increase
-Enemy stats raised (health, accuracy, speed)
-Different enemies start spawning

## Milestones
### START: 11/8/15
so far:
-basic movement, walls, character, shooting, and wall collision detection finished.
### WEEK 1: 11/15/15
-bullet collision detection, health and weapon cooldown meters, class infrastructure to accommodate different types of weapons and enemies.
-if time: basic enemy dummy AI
### WEEK 2: 11/22/15