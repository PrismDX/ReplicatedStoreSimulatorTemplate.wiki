# Struct_BusinessInfo

Business information

**Variables:**

- **Name (Text)**: 

	This is the name the business will use.

- **Color (Linear Color)**: 

	This is the color the business will use.
***
# Struct_CartEntry
 This structure is used when adding products to a cart.

**Variables:**

- **ProductIndex (Integer)**: 

	This is the product index used with [📝 DT_Products](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Data-Tables#dt_products)
- **Count (Integer)**: 

	Product count.

***
# Struct_GlobalSalePrice
This is used when changing the global sale price for a product.

**Variables:**

- **ProductIndex (Integer)**: 

	This is the product index used with [📝 DT_Products](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Data-Tables#dt_products)
- **Price (float)**: 

	The price of a product.
***
# Struct_ProductInfo
Product info for the products.

**Variables:**

- **Mesh (Static mesh)**: 

	This is the static mesh used for the product when placed in shelf.

- **Price (float)**: 
	
	This is the price that will be displayed if using price tag. 

- **Product type (Product Type Enum)**: 

	This is the product type used to match the product shelf when placing / removing products

- **Name (Text)**: 
	
	Product name, used for shelf conditions and product crate label.

- **bStackable (bool)**: 
	
	This determines if the product can be stacked on the Z Axis.

- **Rotation Range (Vector2D)**:

	Random rotation range for products when they are in shelf. X = min rotation, Y Max rotation.

- **ZMultiply (float)**:
	
	This is used to fine tune if pivot point is at the center of product on the Z Axis.

- **Product Spacing (Vector2D)**:
	
	This is used in shelf if UseProductSpacing is enabled on the shelf slot.

- **MaxCrateCapacity (Integer)**:
	
	Value determines how many products you can fit in a product crate.

- **ProductIcon (Material Instance reference)**:
	
	This is the icon / material used as product icon.

***

# Struct_ShelfParentInfo
 This is used to easily track which product are in a shelf when product slot is used as a child.

**Variables:**

- **ProductIndex (Integer)**: 

	This is the product index used with [📝 DT_Products](https://github.com/PrismDX/ReplicatedStoreSimulatorTemplate/wiki/Data-Tables#dt_products)

- **ProductSlot (BP_ProductSlot reference)**: 

	This is used to find the correct product slot efficiently.
***
# Enum_Interaction
Enumerator for interaction

 **Default:**
> * PrimaryInteraction
> * Secondary Interaction
***
# Enum_NotificationType
Notification types to change the color of the notification UI or display type.

**Default:**
> * Error
> * Success
> * Info

***
# Enum_ProductNotify
Enumerator for error notification when using product crates.

**Default:**
> * No space for product
> * Product not matching
> * Empty product crate
> * Wrong product type
> * Empty shelf
> * Product not stackable
> * Product Crate is full

***
# Enum_ProductTypes
Used to give products a product type.

**Default:**
> * Default
> * Warm
> * Fruit
> * Frozen
> * Cold
