----
Key:

* <font color="orange">(variable)</font> - Required
* <font color="green">[variable]</font> - Optional

See the [Commands](https://github.com/DSH105/EchoPet/wiki/Commands) for detailed explanations on each of the commands.

----

## Basic Commands

|Command|Permission|Action|
|:-----:|:--------:|:----:|
|/pet help|`echopet.pet`|View the EchoPet help menu|
|/pet <font color="orange">(type)</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.pet.type.(type)` for both pet types|Spawn a pet by your side|
|/pet remove|`echopet.pet.remove`|Remove your current pet|
|/pet list|`echopet.pet.list`|List the pet types|
|/pet info|`echopet.pet.info`|Provides info on your current pet|
|/pet ride|`echopet.pet.ride.(type)`|Ride and control your pet|
|/pet hat|`echopet.pet.hat.(type)`|Place your pet on your head and wear it like a hat|
|/pet menu|`echopet.pet.menu`|Open the Data Menu GUI for your pet|
|/pet show|`echopet.pet.show`|Show your hidden pet|
|/pet hide|`echopet.pet.hide`|Hide your current pet|
|/pet call|`echopet.pet.call`|Call your pet to your side|
|/pet name <font color="orange">(name)</font|`echopet.pet.name`|Set the name tag of your current pet.|
|/pet mount <font color="orange">(type)</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.pet.type.(type)`|Changes the mount type of your current pet|
|/pet name mount <font color="orange">(name)</font>|`echopet.pet.name`|Set the name tag of your pet's mount|
|/pet mount remove|`echopet.pet.remove`|Remove your current pet|
|/pet default set <font color="orange">(type)</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.pet.default.set.type.(type)` for both pet types|Set the default pet for when you log in|
|/pet default set current|`echopet.pet.default.pet.set.current`|Set the default pet to your current pet|
|/pet default remove|`echopet.pet.default.remove`|Remove your default pet|
|/pet select|`echopet.pet.select`|Open the Pet Selector GUI menu|
|/pet selector|`echopet.pet.selector`|Give yourself the Pet Selector|

### Group Nodes

|Node|Function|
|:--:|:------:|
|`echopet.pet.*`|All permissions under the `/pet` command|
|`echopet.pet.type.*`|All pet type permissions|
|`echopet.pet.type.(type).*`|All pet data permissions for a certain pet type|
|`echopet.pet.ride.*`|All ride permissions|
|`echopet.pet.hat.*`|All hat permissions|
|`echopet.pet.default.*`|All permissions under `/pet default <...>`|
|`echopet.pet.default.set.type.*`|All pet types for `/pet default set <...>`|

----

## Admin Commands

|Command|Permission|Action|
|:-----:|:--------:|:----:|
|/petadmin reload|`echopet.petadmin.reload`|Reload the Configuration File|
|/petadmin help|`echopet.petadmin`|View the PetAdmin Help Menu|
|/petadmin <font color="orange">(player) (type)</font>:<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.petadmin.type.(type)` for both pet types|Spawn a pet by a player's side|
|/petadmin remove <font color="orange">(player)</font>|`echopet.petadmin.remove`|Remove a player's pet|
|/petadmin list|`echopet.petadmin.list`|List the pet types|
|/petadmin info <font color="orange">(player)</font>|`echopet.petadmin.info`|Provides info on a player's current pet|
|/petadmin ride <font color="orange">(player)</font>|`echopet.petadmin.ride.(type)`|Force a player to ride their pet|
|/petadmin hat <font color="orange">(player)</font>|`echopet.petadmin.hat.(type)`|Force a player to wear their pet on their head|
|/petadmin menu <font color="orange">(player)</font>|`echopet.petadmin.menu`|Open the Data Menu GUI for your pet|
|/petadmin show <font color="orange">(player)</font>|`echopet.petadmin.show`|Show a player's hidden pet|
|/petadmin hide <font color="orange">(player)</font>|`echopet.petadmin.hide`|Hide a player's current pet|
|/petadmin call <font color="orange">(player)</font>|`echopet.petadmin.call`|Call a player's pet to their side|
|/petadmin name <font color="orange">(player) (name)</font>|`echopet.petadmin.name`|Set the name tag of a player's pet|
|/petadmin mount <font color="orange">(player) (type)</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.petadmin.type.(type)`|Changes the mount type of a player's current pet|
|/petadmin name <font color="orange">(player)</font> mount <font color="orange">(name)</font>|`echopet.petadmin.name`|Set the name tag of a player's pet's mount|
|/petadmin mount <font color="orange">(player)</font> remove|`echopet.petadmin.remove`|Remove a player's current pet|
|/petadmin default <font color="orange">(player)</font> set <font color="orange">(type)</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.petadmin.default.set.type.(type)` for both pet types|Set the default pet for when a certain player logs in|
|/petadmin default <font color="orange">(player)</font> set current|`echopet.petadmin.default.pet.set.current`|Set the default pet of a player to their current pet|
|/petadmin default <font color="orange">(player)</font> remove|`echopet.petadmin.default.remove`|Remove a player's default pet|
|/petadmin select <font color="orange">(player)</font>|`echopet.petadmin.select`|Open the Pet Selector GUI menu for another player|
|/petadmin selector <font color="orange">(player)</font>|`echopet.petadmin.selector`|Give another player the Pet Selector|

### Group Nodes

|Node|Function|
|:--:|:------:|
|`echopet.petadmin.*`|All permissions under the `/petadmin` command|
|`echopet.petadmin.type.*`|All pet type permissions for PetAdmin commands|
|`echopet.petadmin.type.(type).*`|All pet data permissions for a certain pet type|
|`echopet.petadmin.ride.*`|All ride permissions for PetAdmin commands|
|`echopet.petadmin.hat.*`|All hat permissions for PetAdmin commands|
|`echopet.petadmin.default.*`|All permissions under `/petadmin default <...>`|
|`echopet.petadmin.default.set.type.*`|All pet types for `/petadmin default set <...>`|

## Full List Of Pet Type Permissions

|Pet Type|Image|Permission|
|:------:|:---:|:--------:|
|Bat|![Bat](http://images.wikia.com/minecraft/images/2/2d/BatFace.png)|`echopet.pet.type.bat`|
|Blaze|![Blaze](http://images.wikia.com/minecraft/images/3/31/Blaze_Face.png)|`echopet.pet.type.blaze`|
|Cave Spider|![CaveSpider](http://images.wikia.com/minecraft/images/6/6b/CaveSpiderFace.png)|`echopet.pet.type.cavespider`|
|Chicken|![Chicken](http://images.wikia.com/minecraft/images/5/53/ChickenFace.png)|`echopet.pet.type.chicken`|
|Cow|![Cow](http://images.wikia.com/minecraft/images/9/93/CowFace.png)|`echopet.pet.type.cow`|
|Creeper|![Creeper](http://images.wikia.com/minecraft/images/5/5e/CreeperFace.png)|`echopet.pet.type.creeper`|
|EnderDragon|![EnderDragon](http://images.wikia.com/minecraft/images/4/48/Enderdragon_Face.png)|`echopet.pet.type.enderdragon`
|Enderman|![Enderman](http://images.wikia.com/minecraft/images/2/2d/EndermanFace.png)|`echopet.pet.type.enderman`|
|Ghast|![Ghast](http://images.wikia.com/minecraft/images/7/70/GhastFace.png)|`echopet.pet.type.ghast`|
|Horse||`echopet.pet.type.horse`|
|Human|![Human](http://static2.wikia.nocookie.net/__cb20130329025409/minecraft/images/5/51/Head.png)|`echopet.pet.type.human`|
|IronGolem|![IronGolem](http://images.wikia.com/minecraft/images/1/13/Vg_face.png)|`echopet.pet.type.irongolem`|
|MagmaCube|![MagmaCube](http://images.wikia.com/minecraft/images/0/09/Magma_Cube_Face.png)|`echopet.pet.type.magmacube`|
|MushroomCow|![MushroomCow](http://images.wikia.com/minecraft/images/3/32/MooshroomFace.png)|`echopet.pet.type.mushroomcow`|
|Ocelot|![Ocelot](http://images.wikia.com/minecraft/images/6/60/OcelotFace.png)|`echopet.pet.type.ocelot`|
|Pig|![Pig](http://images.wikia.com/minecraft/images/0/03/PigFace.png)|`echopet.pet.type.pig`|
|PigZombie|![PigZombie](http://images.wikia.com/minecraft/images/d/d1/ZombiePigmanFace.png)|`echopet.pet.type.pigzombie`|
|Sheep|![Sheep](http://images.wikia.com/minecraft/images/b/b1/SheepFace.png)|`echopet.pet.type.sheep`|
|Silverfish|![Silverfish](http://images.wikia.com/minecraft/images/4/41/SilverfishFace.png)|`echopet.pet.type.silverfish`|
|Skeleton|![Skeleton](http://images.wikia.com/minecraft/images/d/dc/SkeletonFace.png)|`echopet.pet.type.skeleton`|
|Slime|![Slime](http://images.wikia.com/minecraft/images/c/ca/SlimeFace.png)|`echopet.pet.type.slime`|
|Snowman|![Snowman](http://images.wikia.com/minecraft/images/5/59/Snowgolemhead.png)|`echopet.pet.type.snowman`|
|Spider|![Spider](http://images.wikia.com/minecraft/images/0/05/SpiderFace.png)|`echopet.pet.type.spider`|
|Squid|![Squid](http://images.wikia.com/minecraft/images/1/14/Squidface.png)|`echopet.pet.type.squid`|
|Villager|![Villager](http://images.wikia.com/minecraft/images/d/d3/Villagerhead.png)|`echopet.pet.type.villager`|
|Witch|![Witch](http://images.wikia.com/minecraft/images/3/36/50px-WitchFace.png)|`echopet.pet.type.witch`|
|Wither|![Wither](http://images.wikia.com/minecraft/images/7/77/Wither_face.png)|`echopet.pet.type.wither`|
|Wolf|![Wolf](http://images.wikia.com/minecraft/images/5/53/BetterWolfFace.png)|`echopet.pet.type.wolf`|
|Zombie|![Zombie](http://images.wikia.com/minecraft/images/b/b2/ZombieFace.png)|`echopet.pet.type.zombie`|

## Data Type Permissions

### For 2.1.0 And After

Data Type Permissions are in the following format:
> `echopet.pet.type.<type>.<datatype>`

For example, in order to use the **Power** Data Type for Creepers, the player will need:
> `echopet.pet.type.creeper.powered`

All data type permissions are as they appear in the Config.yml (in lower case).
For example, to reset a Horse's markings, a player will need:
> `echopet.pet.type.horse.nomarking`

To give access to ALL data types for any pet a player has access to, use:
> `echopet.pet.data.*`

### For Versions Before 2.1.0
Data Type Permissions are in the following format:
> `echopet.pet.data.<datatype>`

For example, in order to use the **Power** Data Type for Creepers, the player will need:
> `echopet.pet.data.power`

All data type permissions are as they appear in the Config.yml (in lower case).
For example, to reset a Horse's markings, a player will need:
> `echopet.pet.data.nomarking`

Note that this does not account for the `echopet.pet.type.creeper` permission.