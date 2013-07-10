----


The `config.yml` is the main Configuration File for the EchoPet plugin, containing many useful features that can be enabled and disabled. If any values are lost from the file, they will automatically regenerate the next time the server restarts or reloads, meaning that if the file is cleared, a default `config.yml` will generate. Comments will also reappear if lost.

The following table can be used as a guide to configuring the config.yml, generated in the `/plugins/EchoPet` directory.

|Configuration Option|Default|Function And Explanation|
|:------------------:|:-----:|:----------------------:|
|commandString|pet|The string used when registering the plugin’s main command. If it is set to **ec**, the main command will be `/ec`.|
|autoUpdate|false|Boolean value that determines whether the plugin automatically downloads new releases without notifying the console.|
|checkForUpdates|true|Boolean value. Activates or deactivates the AutoUpdate Checker. Players with the **echopet.update** permission will be notified of updates if set to true.|
|debug|false|Activates the EchoPet Debug Logger. If an issue is found with the plugin, activate this to find any important stack traces for the developer.|
|autoSave|true|Controls activation of the EchoPet AutoSave Function. Useful to prevent data loss in the event of a server crash.|
|autoSaveTimer|180|The interval at which AutoSave will save all pets to a file.|
|requireDefaultPerm|false|If true, the older **echopet.echopet** permission will be required for using the plugin. Only in place to ease transition to the new permissions system in EchoPet 2.|
|petTagVisible|true|Boolean value. *True*: Pet Name Tags will always be visible. *False*: Pet Name Tags will only be visible when a player hovers over them.|
|startWalkDistance|12|Distance away from the player before their Pet navigates towards them. 12 equates to approx 4 blocks.|
|stopWalkDistance|8|Distance away from the player before their Pet stops navigating towards them.|
|teleportDistance|30|Distance away from the player before their Pet teleports.|
|flyTeleport|false|Boolean value. *True*: As previously in EchoPet 1.5, Pets will continually teleport to their owner if they are flying. *False*: Pets will remain on the ground and only teleport if the player gets too far away.|
|autoLoadSavedPets|true|Boolean value. *True*: Pets saved by AutoSave are automatically loaded when the owner logs in.|
|autoLoadDefaultPets|true|Loading of set default pets can be globally disabled.|
|rideSpeed|0.35|The speed at which the pet travels when ridden by its owner.|
|rideJump|0.5|Height that a Pet can jump.|
|sendForceMessage|true|If a data value is forced by configuration (see below), a message will be sent to the player notifying them of forced data.|

The **pets** Configuration Section of the `config.yml` allows server owners to allow and force any of the data types.