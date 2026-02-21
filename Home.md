![](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/blob/main/wiki/images/Home_1.jpg)

# About
This is a template for a store simulator packed with features and multiplayer support. The goal for this template is to give developers a good starting point when trying to make a store simulator. 

This template comes with features that allow the player(s) to run a store or something similar. The player will be able to order products, restock shelves as well as organize the product crates ordered. Player(s) will also be able to sell the products at the checkout counter by scanning the products after AI place a product on the counter. Selling products will give the store money which will allow the player(s) to spend it in different ways. 

[Join Discord server](https://discord.com/invite/uhQsw5GtTJ)

[Download RSST v0.85 Playable demo](https://drive.google.com/file/d/1pWdgyqS-bMYDXdTj1cFZ7GspU-mVNkN1/view?usp=drive_link)


# Features
* Shelves for products and product crates.
* Checkout.
* Scan products at checkout.
* Checkout Payment methods ( card and cash )
* Money system.
* Global price system.
* Notification system.
* AI ( NPC ) Employees
* AI ( NPC ) Customers.
* UI to order product crates and manage your business / products.
* Multiplayer.
* Build your own store with the included build system.
* Save system to make saving your store easy.
* Easy configuration using data assets.
* More coming soon...

# Roadmap
`❌ Not started 
🔧 In progress 
 ✅ Complete`
* Business sign ✅    
* Building system ✅
* Save and load system ✅
* More components for easier setup ✅
* Added third person template character to AI and Players ✅
* Checkout Payment methods ✅
* Upgrade System ✅
* Store statistics ✅
* Load game UI ✅
* UI Improvements ✅
* Employee AI ✅
   - Cashier ✅
   - Restocking ✅
<br>

* Easy configuration 🔧
* AI Improvements 🔧
* Animations 🔧


<br>

* Improved documentation ❌

<br>

# Next update
[RSST v0.9 preview - ( Youtube )](https://www.youtube.com/watch?v=nNMMWPPWhXY)

<br>

***
> BP_ProductDisplay
  * Blueprint to display easily display products wherever we want it.
  * Auto product scaling depending on product count and bounds. 
  * The ability to preview products in editor without running the game.
  * Fully automatic calculations and settings to configure how the products should be displayed.
  

* Space calculation now has 3 configurable different modes.
    - `Default`- The old space calculation using mesh bounds. **`Recommended for product shelf`**
    - `bUseMaxCapacityScaling` - This will scale the products down to make sure the display has enough space for MaxCapacity found in product info. **`Recommended for product crate`**
    - `bDynamicScaling` - This will give you almost unlimited space in the display slot only limited by how small the products can scale. This will automatically scale down products when needed.


***

> Product crate
  * First iteration of animated product crate.
  * Open and close.
  * New product crate model ( skeletal mesh ).
  * Added BP_ProductDisplay to display products dynamically inside crate.


***

> BP_ProductSlot
  - Product slot rework to use the new BP_ProductDisplay.

***

> Upgrade system
  - Added upgrade description to the structure.
  - Added upgrade value to the structure.
  - Added a new blueprint interface ( BPI_UpgradeListener ) which will allow you to easily implement custom logic on a actor when a upgrade is loaded / purchased.



***

> Character component
  * New inputs to use the product crate.

***
> Build manager
  * Implemented the ability to move built actors.
  * Improved placement validation for more complex models.
  * Added a new interface called BPI_Buildconditions used to prevent selling / moving object under certain conditions e.g. Product shelves with products cannot be sold, and checkouts with customers in queue cannot be moved or sold.

***
> MBP_Checkout
  * Checkout rework.
  * Added Card Terminal ( for Card Payments ).
  * Added the option to use cameras during checkout, can be toggeled in the gameconfig.

***
> UI
  * Fixed an issue when pressing TAB to close the manage business windows would select a focusable widget instead of closing the window.
  * Fixed an issue where the Money widget would display 2x dollar signs due to the construction script appending one.
  * Fixed an issue where storage was displaying incorrect product value.
  * Added base price to the price changer.

***
> Misc
  * Added new checkout counter model.
  * Added client interaction to the interaction interface.
  * Added a new blueprint interface that lets you highlight actors when looking at them ( using material overlay ).


<br>

# Update history

`v0.9` - 22. Feb 2026

`v0.86 - Hotfix` - 10. Feb 2026

`v0.85` - 05. Feb 2026

`v0.8` - 26. Jan 2026

`v0.721` - 26. Dec 2025

`v0.72` - 12. Dec 2025

`v0.71 Hotfix` - 10. October 2025

`v0.7` - 06. October 2025

`v0.65` - 01. October 2025

`v0.6` - 26. September 2025

`v0.5` - 18. September 2025

# News

I've been unable to update the template as frequently as i want to due to limited time.
The updates will continue shortly, and hopefully i can get back to weekly updates!

Thank you for understanding and happy developing!



<br>

> **P.S. I kindly ask for your time to give an honest review on Fab if you have purchased the asset. It will give me some feedback if people like the asset or not. I would really appreciate it! :)**


# Fab
[🔗 Replicated Store Simulator template](https://www.fab.com/listings/851c85af-88f8-4a8f-9ef0-88ceb4021bfc)


