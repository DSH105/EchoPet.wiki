----
Key:

* (variable) - Required
* [variable] - Optional

See the [Commands](https://github.com/DSH105/EchoPet/wiki/Commands) for detailed explanations on each of the commands.

|Command|Permission|Action|
|:-----:|:--------:|:----:|
|/pet help|echopet.pet|View the EchoPet help menu|
|/pet (type):[data],[data];[name] [mount]:[data];[name]|echopet.pet.type.(pet) & echopet.pet.type.[mount]|Spawn a pet by your side|
|/pet remove|echopet.pet.remove|Remove your current pet|
|/pet list|echopet.pet.list|List the pet types|
|/pet info|echopet.pet.info|Provides info on your current pet|
|/pet ride|echopet.pet.ride|Ride and control your pet|
|/pet hat|echopet.pet.hat|Place your pet on your head and wear it like a hat|
|/pet name (name)|echopet.pet.name|Set the name tag of your current pet.|
|/pet mount (type):[data];[name]|echopet.pet.type.(mount)|Changes the mount type of your current pet|
|/pet name mount (name)|echopet.pet.name|Set the name tag of your pet's mount|
|/pet mount remove|echopet.pet.remove|Remove your current pet|
|/pet default set (type):[data],[data];[name] [mount]:[data],[data];[name]|echopet.pet.default.set.type.(pet) & echopet.pet.default.set.type.[mount]|Set the default pet for when you log in|
|/pet default set current|echopet.pet.default.pet.set.current|Set the default pet to your current pet|
|/pet default remove|echopet.pet.default.remove|Remove your default pet|

----

### Group Nodes

|Node|Function|
|:--:|:------:|
|echopet.pet.*|All permissions under the `/pet` command|
|echopet.pet.type.*|All pet type permissions|
|echopet.pet.data.*|All data type permissions|
|echopet.pet.default.*|All permissions under `/pet default <...>`|
|echopet.pet.default.set.type.*|All pet types for `/pet default set <...>`|

### Full List Of Pet Type Permissions

|Pet Type|Image|Permission|
|:------:|:---:|:--------:|
|Bat|![Bat](http://images.wikia.com/minecraft/images/2/2d/BatFace.png)|echopet.pet.bat|
|Blaze|![Blaze](http://images.wikia.com/minecraft/images/3/31/Blaze_Face.png)|echopet.pet.blaze|
|Cave Spider|![CaveSpider](http://images.wikia.com/minecraft/images/6/6b/CaveSpiderFace.png)|echopet.pet.cavespider|
|Chicken|![Chicken](http://images.wikia.com/minecraft/images/5/53/ChickenFace.png)|echopet.pet.chicken|
|Cow|![Cow](http://images.wikia.com/minecraft/images/9/93/CowFace.png)|echopet.pet.cow|
|Creeper|![Creeper](http://images.wikia.com/minecraft/images/5/5e/CreeperFace.png)|echopet.pet.creeper|
|Enderman|![Enderman](http://images.wikia.com/minecraft/images/2/2d/EndermanFace.png)|echopet.pet.enderman|
|Ghast|![Ghast](http://images.wikia.com/minecraft/images/7/70/GhastFace.png)|echopet.pet.ghast|
|Horse||echopet.pet.horse|
|IronGolem|![IronGolem](http://images.wikia.com/minecraft/images/1/13/Vg_face.png)|echopet.pet.irongolem|
|MagmaCube|![MagmaCube](http://images.wikia.com/minecraft/images/0/09/Magma_Cube_Face.png)|echopet.pet.magmacube|
|MushroomCow|![MushroomCow](http://images.wikia.com/minecraft/images/3/32/MooshroomFace.png)|echopet.pet.mushroomcow|
|Ocelot|![Ocelot](http://images.wikia.com/minecraft/images/6/60/OcelotFace.png)|echopet.pet.ocelot|
|Pig|![Pig](http://images.wikia.com/minecraft/images/0/03/PigFace.png)|echopet.pet.pig|
|PigZombie|![PigZombie](http://images.wikia.com/minecraft/images/d/d1/ZombiePigmanFace.png)|echopet.pet.pigzombie|
|Sheep|![Sheep](http://images.wikia.com/minecraft/images/b/b1/SheepFace.png)|echopet.pet.sheep|
|Silverfish|![Silverfish](http://images.wikia.com/minecraft/images/4/41/SilverfishFace.png)|echopet.pet.silverfish|
|Skeleton|![Skeleton](http://images.wikia.com/minecraft/images/d/dc/SkeletonFace.png)|echopet.pet.skeleton|
|Slime|![Slime](http://images.wikia.com/minecraft/images/c/ca/SlimeFace.png)|echopet.pet.slime|
|Snowman|![Snowman](http://images.wikia.com/minecraft/images/5/59/Snowgolemhead.png)|echopet.pet.snowman|
|Spider|![Spider](http://images.wikia.com/minecraft/images/0/05/SpiderFace.png)|echopet.pet.spider|
|Squid|![Squid](http://images.wikia.com/minecraft/images/1/14/Squidface.png)|echopet.pet.squid|
|Villager|![Villager](http://images.wikia.com/minecraft/images/d/d3/Villagerhead.png)|echopet.pet.villager|
|Witch|![Witch](http://images.wikia.com/minecraft/images/3/36/50px-WitchFace.png)|echopet.pet.witch|
|Wither|![Wither](http://images.wikia.com/minecraft/images/7/77/Wither_face.png)|echopet.pet.wither|
|Wolf|![Wolf](http://images.wikia.com/minecraft/images/5/53/BetterWolfFace.png)|echopet.pet.wolf|
|Zombie|![Zombie](http://images.wikia.com/minecraft/images/b/b2/ZombieFace.png)|echopet.pet.zombie|

Data Type Permissions are in the following format:
> `echopet.pet.data.<datatype>`

For example, in order to use the **Power** Data Type for Creepers, the player will need:
> `echopet.pet.data.power`

Note that this does not account for the `echopet.pet.creeper` permission.