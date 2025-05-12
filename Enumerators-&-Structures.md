# Struct_BusinessInfo
# Struct_CartEntry
# Struct_GlobalSalePrice
# Struct_ProductInfo
# Product Info Structure
# Product Info Structure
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
# Struct_ShelfParentInfo
# Enum_Interaction
# Enum_NotificationType
# Enum_ProductNotify
# Enum_ProductTypes