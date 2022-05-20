## Page Content

- [Narrative Structure](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Narrative-Structure)
- [Analysis of level one](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Analysis-of-level-one)
- - [Characters](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/##Characters)
- - - [Playable characters](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Playable-characters)
- - - [Non-playable characters](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Non-playable-characters)
- - [Weapons](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Characters)
- - - [Usable by the player](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Usable-by-the-player)
- - - [Non-usable by the player](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Non-usable-by-the-player)
- - [Destroyable objects](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Destroyable-objects)
- - [Vehicles](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Vehicles)
- [Gameplay](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Gameplay)
- - [Difficulty](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Difficulty)
- - [Player movement](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Player-movement)
- - [Enemies movement](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Enemies-movement)
- - [Lives, coins, and points](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Lives-coins-and-points)
- - [Collision Layout and level map](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design/#Collision-Layout-and-level-map)

# Narrative Structure

The story of Guerrilla War takes us into Cuba around the year 1960. In this game we will reincarnate a new version of Ernesto Guevara better known as Che Guevara if we play as player one or if we play as player two, we will be Fidel Castro. These two heroes will fight against the cruel domination of the king and his army trying to attack landing on the shore secretly, but the king’s military is waiting to attack them. After escaping the ambush of the shore, they will go to destroy the fortress and the coal mine to later attack the capitol and finally capture the palace and kill the king.  

In this run and gun single-player/cooperative game we will have to make our way against a well-prepared army of soldiers with heavy machineries such as tanks, army trains, and helicopters in order to defeat the king. The only hope left for the people living on the island resides in our two heroes.

# Analysis of level one

In this analysis of the first level, we will see everything that appears in this level including the bosses, the weapons, the enemies, the main players, and the vehicles. We will structure in a table the images, the ammo, the range, the hit points, the name, the score, and a little description, even though this will variate depending on the category. 

## Characters
### Playable characters

| Image | Name | hits |Descripition |
| ------------- | ------------- |------------- | ------------- |
|![Screenshot_4](https://user-images.githubusercontent.com/99961049/156929012-11e9f08b-1e43-4387-b12c-7b1ac601ccf1.png)| Che Guevara  | 1  |This is the main character of the game, as any character allied or enemy in this game it has only one hitpoint except for vehicles and bosses.  |
|![Screenshot_12](https://user-images.githubusercontent.com/99961049/156929046-b0ce4cbd-28b2-4866-8c5f-4612efd41a05.png)| Fidel Castro  | 1  |This is the second player of the game, it has exactly the same stats as the first one.  |

### Non-playable characters

| Image | Name |Points |Hits |Description |
| ------------- | ------------- |------------- |------------- |------------- |
|![Screenshot_10](https://user-images.githubusercontent.com/99961049/156929110-a944c1b3-8e13-4f30-aea1-e841a922b3f4.png)| Regular soldier  |100  |1  |This is the regular soldier that will appear through the whole game, this enemy will have a regular machine gun and he will shoot at your position with it as well as throwing grenades at you, if you get to close to him he will also stab you. This enemy can appear in four different ways. The first one and the most common one is running or steady in some position. The second one is using a mortar, the third one is laying on the floor and steady but shooting (this will change his fire rate, instead of shooting three straight bullets in bursts he will shoot the bullets in a trident form and nonstop) and the fourth and last one is inside a tank. Although these are the four ways for this enemy to spawn there is only one enemy in one part of the game that will be putting up trench sacks. This enemy also can have a different path around the level. Some of them go straight and forward, some go horizontally following a straight line, some go doing a diagonal through the level, and some stay in the place without moving. One important matter is that they will only shoot at you if you are in range if not they will only stare at you.|
| ![Screenshot_9](https://user-images.githubusercontent.com/99961049/156929087-8b2508dd-816f-4bce-ac3f-8abf60a7f5f8.png) | Red soldier  |300  |1  |This enemy only appears in some specific moments. The difference from the regular soldier is that he only appears in one form (straight and shooting with the machine gun three shots in bursts, some of them move and some of them don't). He also has no death animation and when he dies he always drops a heavy machine gun. |
| ![Screenshot_13](https://user-images.githubusercontent.com/99961049/156929316-4d3468e4-e52e-40eb-b13c-3ea40f24418d.png)| War prisoner  |1000 if you rescue him and -500 if he dies in the crossfire  |1  |This NPC always appears tied into a pole and asking for help. If you take very long to rescue him there will always appear some enemies that will try to kill him. To rescue him you have to approach and they will untie and disappear. If you rescue one of these NPC while having a weapon equipped you will restore all the ammo. |
| ![Screenshot_23](https://user-images.githubusercontent.com/99961049/156929326-f18752d7-b113-4c84-8d5f-5d9f46b0723c.png)| General  |-  | 30 soldiers  |This general appears in a pre-phase before the final boss. In this phase, he will be surrounded by 4 soldiers all the time (even if you kill them some more will appear) and you cannot damage him, the way to defeat him is to kill around 30 of the regular soldiers that appear around him and then he will go back and enter inside the helicopter (the final boss).  |

## Weapons
### Usable by the player
The weapons don't give you any additional points that's why we removed the slot and added the tiles one in order to know the range of each weapon. 
| Image | Name | Ammo | Range| Description |
| ------------- | ------------- |------------- |------------- |------------- |
|![Screenshot_28](https://user-images.githubusercontent.com/99961049/156929927-a9e40fd6-7339-4a67-bac9-0e98527bb8f8.png)| Machine Gun  |Infinite |3 tiles |This is the default weapon of the game when you start the game you have this weapon and if you run out of ammo for any other weapon this one will be automatically equipped. When you have the weapon equipped you can shoot as fast as you can push de shoot button. When the enemies have this weapon equipped they fire three shots in bursts.|
| ![Screenshot_25](https://user-images.githubusercontent.com/99961049/156929378-e2a3d905-3c1d-4a35-bacf-520ee6ae5d4f.png)   | Grenade  |50| 3 tiles (explosion 1 tile) |This weapon is a single grenade that you can throw in order to do area damage, it throws doing a parabolic path in the direction you are looking, every time you rescue a prisoner, take a new weapon or enter a vehicle the whole ammo will be restored again(50). This weapon is also used very often by enemies. |
|![Screenshot_22](https://user-images.githubusercontent.com/99961049/156929402-9cb7a5b7-d812-41d9-b516-42837e718a8b.png)| Heavy machinegun |50 | 8 tiles (explosion 1 tile)| This machinegun shots bullets that are similar to a missile these bullets are explosive and can destroy everything, also the bullets go through enemies being able to kill more than one enemy per shot but if they collide with a destructible object they won't go through it even they will destroy it. Same as the grenades if we save a prisoner we will get back all the ammo. This weapon is always dropped by the red soldiers.|
|![Screenshot_29](https://user-images.githubusercontent.com/99961049/156930027-bb5a6e06-e30a-4b30-bd77-5b6568e19f88.png)| Flamethrower  |50| 8tiles (explosion 1 tile)|This weapon is the most powerful one and it shoots big flame bullets that go through the enemies so you can kill more than one with one shot also if they collide with a destroyable object the bullets will go through it too when they arrive at the maximum range they create an explosion. You get the ammo back if you save a prisoner. This weapon is only dropped once in a specific part of the level by one red soldier.|
| -   | Knife  |Infinite|Melee | This weapon is not visible in the game, and is used by both the player and the NPCs the only moment where it appears is when an enemy gets too close to you and the result is that both of you stab each other and die.|

### Non-usable by the player
We have removed the ammo slot because the NPCs have unlimited ammo so it doesn't make sense.

| Image | Name | Range| Description |
| ------------- | ------------- |------------- |------------- |
|![Screenshot_16](https://user-images.githubusercontent.com/99961049/156929436-80483b5e-5173-4747-9992-ac094ccdf751.png)| Mine  |Melee | At some points of the level there are some mines on the floor, if you step over one it explodes and kills you. You can't deactivate them. |
|![Screenshot_19](https://user-images.githubusercontent.com/99961049/156929449-609c3557-2906-48f3-866f-2a2a7ce9636e.png)| Mortar  |3 tiles | Some enemies spawn with this weapon in some specific spots, this weapon does exactly the same as a grenade but it has a higher fire rate.  |

## Destroyable objects

| Image | Name | Description |
| ------------- | ------------- |------------- |
|![Screenshot_14](https://user-images.githubusercontent.com/99961049/156929472-7ccfd958-804e-492c-85c3-5f4281eaaaa6.png)| Trench sack  | These trench sacks are displayed all over the game, can be destroyed with explosive weapons such as the grenade, the heavy machine gun, or the flamethrower. They can be used as a cover for normal bullets (the enemies will use them too. There is a specific point where a soldier appears and puts them back in a row).|
|![Screenshot_18](https://user-images.githubusercontent.com/99961049/156929485-3eaf5745-0d33-4f95-9e4c-72b58961f21f.png)| Czech tank trap  | These tank traps are also over the whole level and they can be destroyed with explosive ammo. When not destroyed you can use them as a cover of the machinegun. |
|![Screenshot_15](https://user-images.githubusercontent.com/99961049/156929480-5753ac11-effc-4605-86c1-899e17cebee2.png) | Fence  | This fence is in a specific part of the level and you have to destroy it in order to keep moving, they can be destroyed with explosive ammo, you can't shoot through them with normal bullets.|
|![Screenshot_20](https://user-images.githubusercontent.com/99961049/156929509-d2a5d3d8-f9af-45e8-b40b-2a9dfd28ecd2.png)| Bridge  | At a certain point there is a bridge that can be destroyed with explosive ammo. If it is destroyed you will be forced to walk in the water that slows you. |

## Vehicles

| Image | Name |Points|Hits |Description |
| ------------- | ------------- |------------- |------------- |------------- |
|![Screenshot_26](https://user-images.githubusercontent.com/99961049/156929861-cd41f954-9d24-437c-bcfc-d86a0e6d6011.png)| Military bus  |800|30 with normal bullets 15 with upgraded bullets  |This military bus appears in a specific part of the level and drives horizontally. It comes from the left stops at the right of the screen and deploys some soldiers, it keeps doing so until you destroy it. |
|![Screenshot_24](https://user-images.githubusercontent.com/99961049/156929519-93e8cfce-b044-428a-b636-afdcb1542b32.png)| Helicopter (final boss)  |5000|45 with normal bullets 15 with upgraded bullets  |This final boss has a very simple pattern, it moves from back to front in a straight line shooting non-stop missiles in a trident form. It also deploys soldiers at the right and left part of him.|
|Tank that can be controlled by the player or the enemy:![Screenshot_21](https://user-images.githubusercontent.com/99961049/156929553-3ce5f70f-ac7b-490b-b57b-7cf72127d35a.png)| Tank  |600|One explosive bullet  | The tank can be used by the player and by the NPCs. Some NPCs will spawn inside a tank that can take one upgraded bullet hit but the soldier inside will survive, after the tank is destroyed it will remain four seconds, there, and then it will explode doing damage around him( one tile). There is another type of tank that can be used by the player but if you don't take it fast an enemy will, although he won't be able to move, it will only shoot. If you kill the enemy inside you will be able to take the tank again. When inside the tank you have an amount of fuel that will be running down through time, if you get a new weapon or rescue a prisoner the fuel will become full again and you will be able to use the tank more time if the fuel runs out you will no longer be able to move the tank although you will be able to still shoot. Also inside the tank, you can take the upgraded machine gun as well as the flamethrower, the tank will gain the upgrades that these weapons give. If you don't have any weapon equipped you will use the grenades as ammo (but they will be shot as straight missiles, not like grenades) if you run out of grenades you won't be able to shoot with the tank. |
|![Screenshot_27](https://user-images.githubusercontent.com/99961049/156929845-dc6d992b-1114-46ed-af67-d6ac2dab74a5.png)| Boat  |-|Unhittable  |The boat appears in the river zone and has one special soldier that only appears in this vehicle that is wearing a rocket launcher and shoots at you with it. This boat appears randomly and can appear only at the right, only at the left, or at both sides. Also in the beginning cinematic, you enter the zone with a boat.|

# Gameplay

The goal of the game is to manage to go through the whole level without running out of coins. To do that you will have to keep moving forward following the path of the level. In order to beat it, it's not necessary to kill any enemy, in fact, you can get to the final boss only by destroying the fence (because is the only thing that blocks your way). So to finish the level the only enemy that you must defeat is the final boss. Obviously doing so we would die many times so to get to the end the usual way of playing is to kill all the enemies that stand in our way. As we explained before there are different types of enemies that we can defeat and different types of weapons to use, as well as prisoners to save.

## Difficulty
In this first level, we would say that the difficulty isn't very high probably a 4/10 if it's not the first videogame that you play. In general, if you don't go running without thinking the level can be done without dying more than two or three times, except for two points that have a pick in difficulty. The first point is after destroying the military bus that you enter a zone where there are a lot of tanks. If you enter this zone with an upgraded weapon equipped is not that hard but if you don't have an upgraded weapon the difficulty grows a lot because destroying the tanks with grenades is much harder. The second hard part is the boss. Even the helicopter has a very simple pattern it is very hard to not get hit by the missiles because he is shooting them constantly and they cover a great part of the area, same as before if you enter with an upgraded weapon and shoot very fast you can defeat it very quickly. 
In conclusion, the difficulty of the level isn't very high, in our experience, the thing that made it harder to play was the controls (which we will talk about later) because the game was thought to be played on an arcade, and playing it on the computer is much harder.

## Movement and controls
### Player movement
Everyone in the game can move and shoot in eight directions like the eight directions of a compass. In pc, the way to move the player is the for arrows and with that, the player will move freely around the level but he will be only looking in front. In order to make him look at other directions to aim and shoot you have to press the Z key or the X key, one rotates to the right and the other to the left (obviously you can rebind the keys). To shoot bullets you have to press control and to throw grenades or to enter in tanks you have to press alt. These controls are very difficult to use on a keyboard it is because the game was thought to be played on an arcade. This arcade had two joysticks one for each player and four buttons on every side. The joystick is to move the player and the buttons same as the keyboard to move the aiming, the other two buttons are to shoot and to interact/throw grenades. To start the game on pc is with the 1 key and to put coins with the 5 key, we suppose that in the arcade With the tank happens exactly the same as with the player but if you press the alt key you just will leave the tank. In The arcade, we suppose that to start you will have to use the interact button.

![guerrilla-war-flyer](https://user-images.githubusercontent.com/99961049/156927997-761585e8-babc-41e9-abcb-1ce8b9d6bb64.jpg)

### Enemies movement

We have already talked about the enemies movement at the table before but here we want to get deeper into this matter. There are many different patterns that the enemies have.
- The first ones are enemies that come from the top, walk to a certain position, and stay there for a few seconds, if the player is in range they will shoot if not they will just stay there and when time passes they will go back from where they came from.
- There are some enemies that will do the same but instead of shooting, they will throw grenades.
- Some others will be standing in a place (usually behind a trench sack) and they will throw grenades but if you get too close or destroy the trench sack the enemies will do a little step back and continue shooting.
- Then others will come from the diagonal and shoot in front of them (so in the diagonal not necessarily where the player is).
- Some others (as most of the red ones) will just stand in a position and shoot at you.
- Other ones will appear in the bushes and stay still and shoot at you.
- There are some enemies that will appear from the trenches and shoot at you and throw grenades.
- One type of soldier will come from the top, shoot at the prisoners, and then walk down without shooting and not caring for you, and a very similar one will just walk from right or left or from left to right without shooting.
- Some will jump from the right or the left and shoot at you.
- The enemies inside the tanks will move in a straight line moving forward and back without stopping while shooting at you, when you destroy the tank the enemy will get out of it and do the movement of the first enemy explained.
- Same as with the bushes some enemies will appear from the water.
- The last pattern is an enemy that does the same as the first one but lays on the floor for a moment shots three bullets and the leaves.

## Lives, coins, and points
Since the game was made for an arcade the points are collected all over the game and if you arrived at the end there was a table with the high scores scored in that machine. For every coin put in the machine you have three lives and when you run out of them you can use another coin in the next 10 seconds and respawn. When you use one life you will respawn in the down edge of the camera, the player will walk in a straight line to the low center and it will be immune while doing so (around 3 seconds). You when only lose all of our points if you die three times, meaning a whole coin. To win points you can defeat enemies, destroy tanks and save prisoners.

## Collision Layout and level map

Collision layout

![Screenshot_1](https://user-images.githubusercontent.com/99961049/159176359-1615e3ee-1512-4408-846b-f937f808dd97.png)


Level 1 map

[Click here](https://github.com/softdrawss/Halal_Guerrilla_War/blob/c60966b478a8b22e23dd446a9fb410a1efff0615/Spridesheets/Guerrilla_War_ARC_Map_Level1.png) to see the map of the first level.

# External Links

https://snk.fandom.com/wiki/Guerrilla_War

https://www.youtube.com/watch?v=jCYKNKPXv1w&t=81s

https://www.youtube.com/watch?v=jeiStali9Xg&t=121s

https://www.youtube.com/watch?v=F24gCz4HbsM&t=72s

Also to get all the screenshots and to actually play the game we used an emulator called [MAME](https://www.mamedev.org/).


***

Go [Up](https://github.com/softdrawss/Halal_Guerrilla_War/wiki/Design) or return [Home](https://github.com/softdrawss/Halal_Guerrilla_War/wiki).


