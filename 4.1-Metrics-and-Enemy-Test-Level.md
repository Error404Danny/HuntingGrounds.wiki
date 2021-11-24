As scaling and metrics are important in making a level, there was a test level made with measurements of how certain aspects of a map should be as well as how enemies will behave if those enemies are placed in certain scenarios. This test level was made to help determine how big certain items are and how enemies will be placed on the level. 

# Metric Results with Reasoning
(All the results are in Quake Units)
## _Minimum Width for a Narrow Path_: 40 Quake Units
**Reason:** Using this measurement makes sure that the player cannot move to the sides. This can be used to make a path feel small and claustrophobic.

## _Standard Width for a Path_: 80 Quake Units
**Reason:** 80 Quake Units for a path makes it so that the player can move to the sides of that path. It also feels 

## _Standard Width for Doorways_: 128 Quake Units 
**Reason:** When using one of the in-game textures for doors in Quake, the measurement of those doors is 128 Quake Units. Using that measurement and testing it out in-engine, the door width looks normal and fits in with the scale of the player model. 

## _Standard Width and Height for Half Cover_: 128 Quake Units Wide by 40 Quake Units Tall
**Reason:** This measurement in-engine makes it so that the enemies have a 50-50 chance of hitting the player while behind it. The length of this is big enough where a player can move from one side to another with ease.

## _Standard Jump Height_: 32 Quake Units Tall
**Reason:** With this height, a player can be in front of the obstacle and still make the jump even without gaining speed. Anything higher than this can make the player need to gain speed before making a jump. 

## _Standard Foward Jump_: 128 Quake Units Wide
**Reason:** Making a jump 128 Quake Units forward makes it so that a player can make the jump without having any issues on making it to the other side. This should also make the player be able to jump without running forward. 

## _Difficult Foward Jump_: 192 Quake Units Wide
**Reason:** This measurement was found by making the player run before they jump at the last moment. Going higher than this number will make the player not make the jump. However, this is the max a player can jump and still make the jump even though the player needs to gain speed before jumping. 

## _Stair Step Height_: 16 Quake Units
**Reason:** The player can run toward this step height and still be able to walk up the stairs. Anything smaller than 16 Quake units can work, but the camera bob can become an issue.

## _Steepest Ramp Height_: 144 Quake Units
**Reason:** Using the Convex Merge Tool on Trenchbroom and playing around with wall heights, the measurement happened after seeing that going over this number can lead to having some slowdown on the player if they are running upward the ramp. Also, going over this number can lead to players being able to slide down the ramp if they stop midway. 

## _Standard Room Height_: 144 Quake Units
**Reason:** Making this the standard height makes it so that anything less than this number will make any room feel smaller even if it is just a couple of Quake Units less. Any room that needs to have a higher height also can benefit as adding a couple of Quake Units to this number can make it so that those rooms feel drastically bigger as compared to this number. 

## _Small Room Height_: 112 Quake Units
**Reason:** At this height, the rooms are small enough to convey to the player that this room is a small room. Going below this number can cause the player to hit the roof and sometimes get stuck. Going over this number can break the illusion of this room being small and seem like a normal room height. 

## _Length for a Short Room/Hallway_: 192 Quake Units
**Reason:** There are many options for a size of a room. The decision came to make a small room 192 Quake Units long. Using this measurement, the player can move around the room freely. Also, there is enough space as well to put props that are small or medium sized in the room. 

## _Length for a Longer Room/Hallway_: 400 Quake Units
**Reason:** There are other options that can determine this length, but the way this number was obtained was by testing different lengths of hallways. At 400 Quake Units, the room is able to be filles with props along the sides, the player has more room to move and explore, and it also makes it so that a player can move to an exit or the end of the hallway without getting bored of walking too much to reach the exit or end. 

# Enemy Tests
## 1. Knight
For this enemy, the best way to use their abilities and weaponry is to place them in close quarter combat in tight hallways. This makes it so that their speed is their advantage. Thier attacks are also melee so these enemies need to get close to the player in order to attack. This enemy type can kill the player if the player does not react fast, so using small hallways and tight corners can make this enemy shine even if they are not as strong as other enemies.

Screenshot of scenario where enemy shines the most.
![Knight Test](https://github.com/Error404Danny/HuntingGrounds/blob/main/images/Knight.JPG)
The can make the player go back instead of charging forward. And when more than one Knight appears, it may feel like the player might want to get back. 

## 2. Rottweiler
Rottweilers are weak if they are singled out. They can be taken out with a couple of shots, but when put into a gang, it becomes dangerous and even deadly to a player if they are running low in health. Just like the Knight, the best way to place these are in small close quarter areas, but in groups. 

Screenshot of scenario where enemy shines the most.
![Rottweiler Test](https://github.com/Error404Danny/HuntingGrounds/blob/main/images/Rottweiler.JPG?raw=true)
When more than one Rottweiler appear, then it may cause the player to prioritize the one they want to take down first. Since this is a swarmer enemy type, the more of these enemies are at one time, the harder it will be for the player to prioritize which one needs to be taken out. 

## 3. Grunt
This ranged enemy works best when put in areas where they can get higher ground or if there is cover that can help block player attacks. They also work in open areas as they do not need to get close to the player in order to attack. They do not have the weapon with the most damage, but this enemy type can be placed in any height and still attack the player, which is something that neighed the Rottweiler or the Knight can do. 

Screenshot of scenario where enemy shines the most.
![Grunt Test](https://github.com/Error404Danny/HuntingGrounds/blob/main/images/Marine.JPG?raw=true)
Making the player have a shootout from one side of the map to the other makes it so that the Grunt can have a chance to shoot at the player and also hide from the player using cover. This is one of the enemy types that is a ranged enemy. If there are more than one grunt on the field, then it will encourage the player to take cover to avoid damage from either enemy. 

## 4. Shambler
The only enemy type that can do ranged and melee attacks is the Shambler. This enemy type is hard to kill and has different attack patterns than the other enemies. This enemy is not to be taken lightly and can-do huge amount of damage and take a lot of damage. The best way to use this enemy is to use it sparingly and in open areas where cover is abundant and enemies are lacking. 

Screenshot of scenario where enemy shines the most.
![Shambler Test](https://github.com/Error404Danny/HuntingGrounds/blob/main/images/Shambler.JPG?raw=true)
The fact that this enemy is a dual attacker makes it so that the player needs to change their strategy when facing this enemy. Not one strategy can work on the Shambler and seeing that big rooms can benefit the most with this enemy can lead to interesting choices that the player can make, especially if paired with other enemy types in a single room. 
