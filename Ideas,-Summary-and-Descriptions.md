**Ideas and Summary**:

Ideas:

Bird’s Eye View

Base Health and “Armor”

Player gets a character/sprite.

Player character can move around the base (Clockwise/Counter Clockwise).

Upgrade: Repairs for base

Upgrades

3D Graphics

Controls: ‘A,’ ‘D,’ and mouse buttons

Enemies appear from the sides of the screen.

Enemies stop at a distance and fire projectiles.

more enemies appear each wave as the game progresses.

Win condition isn’t a thing. You just try to get a high score of the wave you are on.

Gain money when an enemy is killed.

At the end of each wave you are given the option to continue or upgrade.

Upgrade: Temporary movement speed increase for player.

Wave ends when all enemies are killed.

Infinite ammo capacity. 

Summary:

Theme - Base Defense

Game will have - a Player, a Base, Enemies, Pickups, Upgrades, Rounds

The Player - The player will have the ability to move around the base in a full circle rotation (clockwise and counter-clockwise). The player will also have the ability to shoot projectiles at enemies. The player will not have health and will not have armor.

The Base - The base will have health and armor. Damage will harm the armor first then the health. If the base’s health hits zero, the user will be given a game over and they will have to reset the game. The base can be repaired and be given new armor during a resting phase (this will require gold to do).

The Enemies - The enemies will attack the base. They will spawn off screen and travel towards the base. They will stop at a certain distance then attack by shooting projectiles. The projectiles will harm the base by a certain amount. Enemies do not have health, they will work off of a one-hit, one-kill system. Enemies will drop gold when killed.

_The Pickups - The pickups will be currency. The currency will be gold. After killing an enemy, they will drop gold. The gold will be pulled in by the base (like a magnet). The gold will be used to repair the base, provide new armor, increase the movement speed of the player, and the fire rate of the player. The base upgrades will persist after rounds but player upgrades will need to be rebought. Player upgrades will be active when the new round starts._

The Upgrades - The upgrades will be applied to the player and base. The base can be repaired and be given new armor. The player can obtain a speed boost and/or a fire rate boost. Player upgrades will need to be rebought after each round while the base upgrades will persist after rounds. If the base has full health, that upgrade will not be purchasable. If the base has full armor, that upgrade will not be purchasable.

The Rounds - The game will run off of a round system. Each round will have a set number of enemies to defeat before the next round can start (for example: round one - kill five enemies, round two - kill ten enemies….). The game will have multiple rounds. Once the last round is beaten, the win screen will be shown.


**Descriptions**:

This document will explain the various elements of the game:

Base - The base is a non-moveable object. It will be placed in the center of the screen (in the middle of the camera view). It will have two health variables: an hp health variable and an armor health variable. Damage will be applied to the bases armor first then the hp. Hp health will only be effected if the armor health is zero. If the bases hp health hits zero, the game will end. Damage will be applied to the base when a projectile hits it. Projectiles will despawn when it collides with the base. The base should have 500 health: 300 hp health and 200 armor health. The damage the base receives should be 10 damage. The base will have two purchasable upgrades: a repair upgrade that will restore the bases hp health back to full and an armor repair upgrade that will restore the bases armor health back to full. The price for these upgrades should be 20 gold each.    

Player - The player is a moveable object. It will move in a circular rotation around the base in a clockwise and counterclockwise direction. The player does not have health and does not have armor. The player will be able to shoot projectiles. The projectiles will move in a straight line. The player can be upgraded with purchasable upgrades. The player will have two available upgrades: a speed upgrade which will increase the player’s movement speed and a rate of fire upgrade which will increase the player’s firing speed. These upgrades will need to be repurchased after every round to regain the effect. The price for these upgrades should be 15 gold each and double (so next time it will be 30 then 60…..). Enemy projectiles will not affect the player. Enemy projectiles should despawn when they hit the player. When the player’s projectile hits an enemy or an enemy projectile, the player’s projectile will despawn. Player’s speed increase should be two greater than default speed and fire rate should be 0.5 greater than default fire rate.

Enemy - The enemy is a moveable object. It will spawn in a location outside of the screen and move towards the base. Once the enemy is at a certain distance from the base, the enemy will stop moving and begin to fire projectiles at the base. The enemy's projectile should deal 10 points of damage to the base.The enemy will not have armor. The enemy will not have health. When the players projectile hits an enemy, it should despawn. Rounds rely on enemies. Each round will have a set amount of enemies that the player will need to defeat in order to move to the next round. At the beginning of each round, a timer delay will occur before enemies spawn. This delay timer should be three seconds. Enemies should spawn in as followed: after three seconds, a new enemies object will appear. This should be changed if too hard for users. After killing an enemy, the player will receive 5 gold.
