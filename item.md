# Item Objects

Item objects are meant to represent physical items that you have on your character. These may or may not be equipped.

## acBonus

Type: Function  
Editable: True  
Description: The acBonus function is called with two arguments: `character` and `acBonus`. Character is the character in question, while acBonus is what the character currently believes its acBonus to be. You are expected to return the actual acBonus. You do not have to define this function if your item does not impact the acBonus.

## baseAC

Type: Function  
Editable: True  
Description: The baseAC function is called with two arguments: `character` and `baseAC`. Character is the character in question, while baseAC is what the character currently believes its baseAC to be. You are expected to return the actual baseAC. You do not have to define this function if your item does not impact baseAC.

## enabled

Type: Boolean  
Editable: True  
Description: If true, this item is able to modify things like AC. This flag is meant to give you a quick and easy way to unequip an item. It's still on your character sheet, but doesn't *do* anything.

## name

Type: String  
Editable: True  
Description: The name of this item. The system does not directly use this value, it is mostly for your own benefit.