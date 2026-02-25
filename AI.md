# BP_NPC_Customer
 This is the customer blueprint for the AI, this will be spawned during runtime to get customers into your store.

# BP_CustomerSpawner
The Gamemode spawns customers at these locations as long as max customers is not reached and they leave at a random one, You can place multiple of these in your world. Max customers is configurable in data asset GameConfig found in the config folder.

# BP_NPC_Employee
 This is the blueprint for the Employee AI. They also require the BP_EmployeeRestingLocation to spawn.

Hireable employees are generated on begin play currently. This is found in the BPC_RSSTGameState. You are able to generate applications by using the GenerateEmployeeList function found in BPC_RSSTGameState.

Employee names are randomly selected from DT_FirstName and DT_LastName, so you'll be able to add more there. ( The data tables are using the same struct, but the gender value is not used on the last name.)

# BP_EmployeeRestingLocation 
 This is used to spawn the employees and give them a resting location. You will need to have as many of this blueprint placed in the world as the count of employees for them to spawn. They will rest at this location when they have no work to do.

# BP_StoreBounds
 Use this to let customers go inside your store and wander within its bounds. Simply just drag it into the world and scale it to fit your interior!
