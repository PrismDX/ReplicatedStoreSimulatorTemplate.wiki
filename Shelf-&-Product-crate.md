# BP_ProductDisplay
 This is a new blueprint that is used to display products using the product info wherever we want.
 This has the same functionallty as the old product slot, with some few additions.

Select the product you want to display with the product index, the product info is taken from the DT_Products data table.
Change the amount of products with the product count.

Display options also support stuff like use spacing for product and random rotation.

- Space calculation now has 3 configurable different modes.
    
    - `Default`- The old space calculation using mesh bounds. This is enabled if `bUseMaxCapacityScaling` and `bDynamicScaling` is disabled.
    - `bUseMaxCapacityScaling` - This will scale the products down to make sure the display has enough space for MaxCapacity found in product info. 
    - `bDynamicScaling` - This will give you almost unlimited space in the display slot only limited by how small the products can scale. This will automatically scale down products when needed.



# BP_ProductSlot

This blueprint is a shelf slot and is meant to be used multiple times. (Actor tick is disabled by default and gets enabled when needed (Interpolation)).

It uses instanced static mesh so it can support alot of "products" in the shelf also allowing to have many shelves active without unnecessary drawcalls.

This has been updated to use the new BP_ProductDisplay. But the functionallity remains similar. 

I recommend that you create a blueprint that will act as a shelf (static mesh) with 1 or more product slots ( and price tags if you want that ).  See [📘 MBP_ProductShelf](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Shelf-&-Product-crate#mbp_productshelf)

Max product count in the shelf slot is calculated by the product mesh size (mesh bounds) + the active spacing between products you use, so bigger products = less space and smaller = more.

Simply just scale the actor for more space and it will update accordingly

Products added to a shelf is also assigned random rotation depending on the Rotation range ( Product Info ) to make it more inconsistent with product placement.

#

**Variables:**

- **ProductType (Product Type Enum)**:

	This determines what the allowed product type for the shelf ( *Enum_ProductTypes* ) and is used to see if the product crate product has the same type when adding or removing products from the shelf.

- **bEnableDebug (bool)**: 	

	This enables debug mode which will alow you to see the surface area and bounds used to calculate shelf size as well as debug messages using print string. Instanced static mesh position is also indicated by the white arrow.
	


- **Spring Effect (bool)**: 

	Interpolate product centering instead of instantly placing it at centered position ( determined by mesh size, max count ( determined by mesh size and surface area ) and spacing ) adding a spring like effect to the products when it centers the instanced static mesh.

- **Spring Speed (float)**:
	
	This determines how fast the interpolation happens if SpringEffect(bool) is enabled.

-  <s> **Price Tags (Array *BP_PriceTag* reference)**: 
    
   This allows you add and select multiple *BP_PriceTag* blueprints from the world using the picker tool to connect it to the product shelf so the product shelf can update the text value in *BP_PriceTag* when the first product is added to the shelf.</s>

- **Use spacing from product (bool)**:

	When enabled, this will use the spacing value that is in the product info of the product you are adding to the shelf. This spacing value will be added between the products in the shelf.

- **Shelf product spacing (Vector2D)**:

	This is the spacing value for X and Y when placing products. This only works when *use spacing from product* is disabled	

- **bUsePriceTag (bool)**: 	

	When enabled a price tag will be added to the product slot displaying the price of the current product.
	
- **Pricetag Offset (Transform)**: 	
 
	This is used to position the price tag relative to the product slot as you cant modify child actors directly when used in a blueprint.

- **bResetEmptyShelf (bool)**: 	
 
	Enabled by default. Disable this to manually reset shelf and prevent different products to be added even if the shelf is empty.

***

# MBP_ProductShelf
 This is a master blueprint used with the shelf component ( [📘 BP_ShelfComponent](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Components-&-Interfaces#bp_shelfcomponent) ) to make it easier for AI to find the correct shelf containing the correct product. This blueprint also uses the tag "ProductShelf" for the AI to be able to find the shelves and interact with it.

***

# BP_ProductCrateShelf
  This is just a blueprint containing multiple product crate slots ( [📘 BP_ProductCrateSlot](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Shelf-&-Product-crate#bp_productcrateslot) ) to make a shelf for the product crates.

***

# BP_ProductCrateSlot
  This is a product crate slot blueprint used to place a product crate in a shelf.

#
**Variables:**

- **ProductCrate (BP_ProductCrate reference)**:
 
	Product crate reference get stored when product slot is occupied.

***

# BP_ProductCrate
This blueprint is the product crate that the player is holding which contains product info and product count. This is used to put products in the product shelf aswell as remove them and add it to the product crate.

Update:

This has been updated to use the new BP_ProductDisplay. But the functionallity remains similar. 


#
**Variables:**
- **ProductIndex(Integer)**:

	This determines which product that is inside the product crate. Information is taken from the product data table ( [📝 DT_Products](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Data-Tables#dt_products) )

- **ProductCount (Integer)**:
 
	This determines how many products inside the product crate.

- **bUseProductIcon (bool)**: 

	Enable product icon on the product crate, uses icon ( Material instance ) from product info.  See -> ( [📃 Struct_ProductInfo](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Enumerators-&-Structures#struct_productinfo)  )

***

# BP_PriceTag
This blueprint is an actor which contains a text component used to display the price of the product in shelf ( currently takes price from the product crate ) Change behaviour in BP_ProductSlot. Position and rotation is controlled in BP_ProductSlot, see Variables.
