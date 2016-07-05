# Character Class

The Character class only handles things that are generic across all of the systems that maria-character supports. This is a pretty small list. For more system-specific information you should look at [[FifthEditionCharacter|fifth-edition-character]] or [[D20Character|d20-character]] classes.

## name

Type: String  
Editable: True  
Restrictions: Cannot share a name with another character that you own.

## actions

Type: Object where the keys are action names and the values are [[Action objects|action]].  
Editable: True  
Restrictions: None

## items

Type: Array of [[Item objects|item]]  
Editable: True  
Restrictions: None

## features

Type: Array of [[Feature objects|feature]]  
Editable: True  
Restrictions: None