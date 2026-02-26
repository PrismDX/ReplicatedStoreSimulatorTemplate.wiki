![](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/blob/main/wiki/images/Home_1.jpg)

# About
This is a template for a store simulator packed with features and multiplayer support. The goal for this template is to give developers a good starting point when trying to make a store simulator. 

This template comes with features that allow the player(s) to run a store or something similar. The player will be able to order products, restock shelves as well as organize the product crates ordered. Player(s) will also be able to sell the products at the checkout counter by scanning the products after AI place a product on the counter. Selling products will give the store money which will allow the player(s) to spend it in different ways. 

[Join Discord server](https://discord.com/invite/uhQsw5GtTJ)

[Download RSST v0.91 Playable demo](https://drive.google.com/file/d/1fsAGElbpn9FfeZLMpQqfcKLChGHil_11/view)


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

<br>

 >  BP_StoreBounds

- This actor is to specify where the inside the store is. Just scale it to the store interior, and the customers will go there to enter and stay the blueprint bounds when looking for the products, except when entering/leaving the store.

 >  Customers

 - Customers will now enter the store before starting to look for products, If they cannot find the product they are looking for (config amount ) of times they will ignore that product and move on to the next. This prevents the customer of permanently walking around.

- Customer now checks the sale price before buying, Then deciding if its too expensive to buy.

- Customers now stores the current price after checking if its too expensive. This will be used at checkout to prevent the players to change price while the customers are walking to the checkout.

 >  Save System

- Auto saving has been added. (Config option)
- Auto save frequency is configurable in game config.

 >  Product crate

- Added all the display options to control the product display.
- Added box collision to the actor to have proper collision when being scaled.
- Adding new product crate is now very easy, just by creating a child of BP ProductCrate. ( Scale the crate for more or less space ).
- Added Attachment transform to be able to tweak how the crate is held relative to the camera. ( configurable per crate ) 



 >  Bugs

 - Fix for unintended behavior and invisible products on different engine versions.
 - Fixed the Starting money config option to applying correctly.


<br>

# Update history

`v0.91HF` - 26. Feb 2026

`v0.91` - 25. Feb 2026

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


