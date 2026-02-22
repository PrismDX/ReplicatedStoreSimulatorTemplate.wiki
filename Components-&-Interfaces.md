# BPC_RSSTCharacter
This component handles most of the interaction replication and inputs such as Pick up/drop product crate and add/remove from shelf..

# BPI_InteractionInterface
Add this interface to any actor you wish to interact with. All interaction happens server sided though the character component.

# BP_ShelfComponent
 This component is added to the product shelves to have we don't have to loop through every product slot in order to find out if a shelf has products. Used for AI.

# BP_CustomerComponent
This is added to the ai to generate shopping list and adding stuff to their "cart".

# BPC_DynamicTagReplicator
This just replicates dynamic tags without having to setup tags in the config.

# BPC_BuildingManager
This component handles the building system and will allow you to open the build menu and place objects.

# BPI_SaveLoad
This interface is used to call save and load on every blueprint that has this implemented

# BPC_SaveManager
This component is added to the GameMode to call Save and Load on every blueprint that has the BPI_SaveLoad interface implemented

# BPC_RSSTStatistics
This component is added to the GameState to enable usage of statistics

# BPC_RSSTUpgrade
This component is added to the GameState to enable purchasable upgrades.

# BPC_Employee
This component is needed for the employee to set their idle state aswell as needed restocking values. This component also holds the employee stats which is also found in the RSST gamestate component

# BPI_Buildconditions
 This interface has been added to prevent moving / selling when certain conditions are not met. e.g. you will not be able to sell a productshelf if it has products in it.

# BPI_HighlightComponent
 This will display a outline when looking at the actor.

 Adding this interface to a actor will highlight it when you are looking at it as long as the conditions implemented are met. This will allow us to easily show interactables and we can use the condition to chose when to highlight. E.g. Must be in build mode to be highlighted.

# BPI_UpgradeListener 

This will call the upgrade events on the actor its implemented in. This will allow us to do custom logic when a certain upgrade is purchased or loaded. 
