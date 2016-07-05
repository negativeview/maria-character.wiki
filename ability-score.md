# Ability Score

An Ability Score object represents an ability score, such as Strength.


## abbreviation

Type: String  
Editable: False  
Description: The abbreviation of this ability score. For example, "Str."

## modifier

Type: Number  
Editable: False  
Description: The modifier for this ability. This is computed by taking Math.floor((value - 10) / 2). This is auto-computed for you and cannot be directly set.

## name

Type: String  
Editable: False  
Description: The full string name of this ability score. For example, "Strength."

## value

Type: Number  
Editable: True  
Description: The value of this ability for your character. This number should be a positive number.