***

Key:

* <font color="green">Command</font>
    * <font color="orange">(variable)</font> - Required
    * <font color="blue">[variable]</font> - Optional
    * <font color="red">Permission</font>
    * <font color="purple">Available Group Nodes</font>

***

* /pet <font color="orange">(petType)</font> <font color="blue">[mountType]</font>
    * Creates a pet with the specified mount
        * Data can be specified after the colon, with each value separated by commas
            * For example:
            > /pet sheep:baby,orange
        * Mounts are optional and will not be spawned if a type is not defined
        * Pet names can be specified after a semi-colon
            * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
            * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
            * For example:
            > /pet sheep;&6Sheep
        * Names can be combined with data in the same argument:
            * For example:
            > /pet sheep;&6Sheep:baby,orange
            > /pet sheep:baby,orange;&6Sheep
    * <font color="red">echopet.pet.type.(petType)</font> AND <font color="red">echopet.pet.type.[mountType]</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.type.*</font>

***

* /pet <font color="orange">name</font> <font color="blue">[new pet name]</font>
    * Set the name tag of your pet
    * <font color="blue">[new pet name]</font>
        * The new name to be applied to your pet
        * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
        * Can include spaces
    * <font color="red">echopet.pet.name</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">name</font> <font color="orange">mount</font> <font color="blue">[new pet name]</font>
    * Set the name tag of your pet's mount
    * <font color="blue">[new pet name]</font>
        * The new name to be applied to your pet's mount
        * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
        * Can include spaces
    * <font color="red">echopet.pet.name</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">remove</font> <font color="blue">mount</font>
    * Removes your currently active pet
    * Removes your pet's mount if specified in the second argument
    * <font color="red">echopet.pet.remove</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">mount</font> <font color="blue">(mountType)</font>
    * Changes the mount of your currently active pet
        * Data can be specified after the colon, with each value separated by commas
            * For example:
            > /pet mount sheep:baby,orange
        * Pet names can be specified after a semi-colon
            * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
            * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
            * For example:
            > /pet mount sheep;&6Sheep
        * Names can be combined with data in the same argument:
            * For example:
            > /pet mount sheep;&6Sheep:baby,orange
            > /pet mount sheep:baby,orange;&6Sheep
    * <font color="red">echopet.pet.type.(mountType)</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.type.*</font>

***

* /pet <font color="orange">list</font>
    * Lists all available Pet Types and corresponding Data Types
    * Types that the sender does not have permission for will show in **RED**
    * Types that the sender has permission for will show in **GREEN**
    * Data Types are not affected by permissions
    * <font color="red">echopet.pet.list</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">info</font>
    * Provides information on your currently active Pet
        * Pet Type
        * Name
        * Data
        * Mount Type
        * Mount Name
        * Mount Data
    * <font color="red">echopet.pet.info</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">default</font> <font color="orange">(parameters)</font> set</font> <font color="blue">(petType)</font> <font color="blue">[mountType]</font>
    * <font color="orange">set</font>
        * <font color="orange">(petType)</font> <font color="blue">[mountType]</font>
            * Sets your Default Pet
                * Data can be specified after the colon, with each value separated by commas
                    * For example:
                    > /pet default set sheep:baby,orange
                * Pet names can be specified after a semi-colon
                    * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
                    * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
                    * For example:
                    > /pet default set sheep;&6Sheep
                * Names can be combined with data in the same argument:
                    * For example:
                    > /pet default set sheep;&6Sheep:baby,orange
                    > /pet default sheep:baby,orange;&6Sheep
            * <font color="red">echopet.pet.default.set.type.(petType)</font>
            * <font color="red">echopet.pet.default.set.type.[mountType]</font>
            * <font color="purple">echopet.pet.*</font>
            * <font color="purple">echopet.pet.default.*</font>
            * <font color="purple">echopet.pet.default.set.type.*</font>
        * <font color="orange">current</font>

* /pet <font color="orange">default set</font> <font color="blue">(petType)</font> <font color="blue">[mountType]</font>
    * Sets your Default Pet
        * Data can be specified after the colon, with each value separated by commas
            * For example:
            > /pet default set sheep:baby,orange
        * Pet names can be specified after a semi-colon
            * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
            * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
            * For example:
            > /pet default set sheep;&6Sheep
        * Names can be combined with data in the same argument:
            * For example:
            > /pet default set sheep;&6Sheep:baby,orange
            > /pet default sheep:baby,orange;&6Sheep
    * <font color="red">echopet.pet.default.set.type.(petType)</font>
    * <font color="red">echopet.pet.default.set.type.[mountType]</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.default.*</font>
    * <font color="purple">echopet.pet.default.set.type.*</font>

***

* /pet <font color="orange">default set current</font>
    * Makes your currently active Pet your Default Pet
    * <font color="red">echopet.pet.default.set.current</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.default.*</font>

***

* /pet <font color="orange">default remove</font>
    * Makes your currently active Pet your Default Pet
    * <font color="red">echopet.pet.default.set.current</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.default.*</font>