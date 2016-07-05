# Feature Objects

Feature objects are meant to represent features of your person that cannot be equipped or unequipped. This often manifests as class or race features in systems that have races and classes.

## acBonus

Type: Function  
Editable: True  
Description: The acBonus function is called with two arguments: `character` and `acBonus`. Character is the character in question, while acBonus is what the character currently believes its acBonus to be. You are expected to return the actual acBonus. You do not have to define this function if your item does not impact the acBonus.

## baseAC

Type: Function  
Editable: True  
Description: The baseAC function is called with two arguments: `character` and `baseAC`. Character is the character in question, while baseAC is what the character currently believes its baseAC to be. You are expected to return the actual baseAC. You do not have to define this function if your item does not impact baseAC.

## name

Type: String  
Editable: True  
Description: The name of this item. The system does not directly use this value, it is mostly for your own benefit.