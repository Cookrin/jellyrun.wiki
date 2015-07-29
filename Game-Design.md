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

Gameover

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

Gameover

### Nodes/Sprites

#### Entity (abstract superclass)

Player-Jellyfish

Enemy-Fishes

#### WorldObject (abstract superclass)

Backgrounds

Buttons

# MVP Milestones
## Week 1 (7/13 - 7/17/2015) - finishing the basic scene and Jellyfish's movement

・[done]Create the gameplay scene(including  the return-to-lobby button)

・[done]Create the Lobby(including  the Single Player and Multiplayer buttons)

・[done]Tap and swipe Jellyfish to move

・[done]Make Jellyfish collide when hitting the walls

・[done]Create the fishes' vertical attack pattern

## Week 2 (7/20 - 7/24/2015) - finishing a playable build

・[done]Implement the attack patterns(horizontal, follow, etc) and combine them

・[done]Make the player got killed when got hit by the enemy

・[done]Add a gameover scene and trigger it when the jellyfish dies

・[done]Update the player's highest score and the accumulative times of Death

・[done]Show the highest score and the Death's times on the gameover scene

・[done]Make a bigger background and set the background move ahead

## Week 3 (7/27 - 7/31/2015) - finishing the multiplay mode

・[wip]Refine the single play mode

・[wip]Add the multiplay mode

・・Create the SceneManager and JSONPacker

・・Get one player's Jellyfish position and show its Sprite Jelly on the other player's gameScene

・・Fishes' movements are the same on both two players' gameScene 

・・The game is not over until two players all die

・・・When one player died(fishHitJelly),  he/she can watch the other player playing

・・Get scores of two players and show it by pop-up

・[open]Implement the user test

・[wip]Design and polish the backgrounds, Jellyfish(the player) and fishes(the enemy)
## Week 4 (8/3 - 8/7/2015) - finishing polishing the game

・[open]Make the Tutorial

・[open]Create App Icon

・[open]Implement the user test

・[open]implement the API of leaderboard

・[open]Make the jellyfish animation when it swims and die

・[open]Screenshots when the jellyfish dies

・[open]Make the fishes animation when they swim and hit the jellyfish

・[open]Add the sound of gameplay

## Week 5 (8/10 - 8/14/2015)

・[open]refine the game play and refactor my code

・[open]Write game description for App store

・[open]Confirm if Android release is feasible

・[open]register launching the game