# How to use

Add more upgrades in Enum_RSSTUpgrade.

Add more upgrade types to Enum_RSSTUpgradeType.

Then use DT_RSSTUpgrades to assign prices and requirements for each upgrade.

if you enable bUseRequirement the upgrade will require that you have the upgrade specified in the requirement variable found in DT_RSSTUpgrades. ( Disabled means unlocked by default ).

<hr> 

## Upgrade type : Expansion
This is used with actor tags. Simply apply the upgrade name as actor tag on any actor, and it will be deleted if the upgrade is aquired. e.g ( "Expansion II" as actor tag ) Any actor / mesh with that tag will get destroyed when the upgrades are loaded.

<hr> 

## Upgrade type : Products

Buy these upgrades to unlock more products to sell. Customers will only look for the products you have unlocked.


<hr>

Saving and loading is called from the game state.



