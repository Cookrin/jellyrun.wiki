# Objective

In this running game, move the player(jellyfish) forward and escape from bullets' attack to earn scores by tapping or swiping the screen. There are no Levels but several enemies(fishes)' attack patterns. The game focuses on reflex based challenges. It features a beautiful sea world and creates water reflections when the jelly is moving. Also should create a game lobby to access to the single play mode or the multiplay mode in which should match two persons to play together.

# Gameplay Mechanics

The world contains the jellyfish, fishes, and backgrounds. The world background can be changed randomly in each play. 
The jellyfish can move and kill the fishes by its skills. The jellyfish's skill is reborn by getting specific items and can be launched by tapping the jellyfish. It will move in a circle that your swipe. The skill can benefit the player in a certain way, such as killing or freezing all the fishes, speeding up without getting hit, etc.
Fishes move in several patterns and kill the jellyfish by hitting it. 

# Level Design

There are no levels but random mechanics to launch the attacks.

The game tutorial will take less than 1 minute and should test the users with different fishes' attack patterns. Teach them how to escape from fishes' attack and that game is over when got hit. The attack patterns can be combined and appear randomly and shoot toward the player to create a more challenging experience.

# Technical

## Scenes

Lobby

GameScene

## Controls/Input

### Jellyfish

Tap and Swipe based controls

Tap left/right to move left/right

Swipe a circle to move circle

When the skill is stacked full by time, launch the skill to kill fishes

### Fishes

Move in different patterns

Patterns can be combined

Kill the Jellyfish when touching it

## Classes/CCBs

### Scenes

Lobby

Gameplay

### Nodes/Sprites

#### Entity (abstract superclass)

Player

Enemy

#### WorldObject (abstract superclass)

Backgrounds

Buttons

# MVP Milestones
## Week 1 (7/13 - 7/17/2015) 

7/13 Create the gameplay scene

7/13 Create the player and the enemy

7/16 Tap and swipe the player to move

7/17 design the enemies' attack patterns

## Week 2 (7/20 - 7/24/2015) - finishing a playable build

7/23 Implement the attack patterns and combine them

7/24 Make the player got killed when got hit by the enemy

7/24 Create App Icon

## Week 3 (7/27 - 7/31/2015)

Implement the user test

7/27 Create the lobby scene

7/27 Add the multiplay mode

7/29 Tutorial

7/30 Save user data -- the highest score

7/31 Finish and polish the gameplay

## Week 4 (8/3 - 8/7/2015) - finishing core gameplay

Refine the gameplay

8/3 Make the jellyfish animation when it swims and die

8/3 Screenshots when the jellyfish dies

8/5 Make the fishes animation when they swim and hit the jellyfish

8/7 Add the sound of gameplay

Determine what other polish is needed

Implement the user test

## Week 5 (8/10 - 8/14/2015)

Polish the design

Refine the gameplay

Write game description for App store

Confirm if Android release is feasible

Launch the game