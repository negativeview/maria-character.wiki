# D20 Character

Note that D20 Character is a strict superset of the [[Character|Home]] class. Read that page as well to see what properties it picks up from there. This page will only detail the additions.

A D20 Character is a character built on a D20 system. This basically means D&D and Pathfinder for now. This class adds properties common to all, or at least the vast majority of those systems.

## abilityScores

Type: Array of [[Ability Score|ability-score]] objects.  
Editable: False  
Description: This is an array of ability scores. In most D20 systems, these are things like "Strength" and "Intelligence." You cannot add or delete things from this array, your choice of D20 system sets it for you.

## classes

Type: Array of Strings  
Editable: True  
Description: For the time being this is just an array of strings. The system doesn't directly know or care what these strings mean. It mostly uses just the number of elements in the array to determine what level character you are.

## effectiveLevel

Type: Function  
Editable: False  
Description: Call effectiveLevel("Rogue") to get back the number of levels you have in Rogue. This is mostly useful for user-defined functions on things like class abilities. For instance, using this your "Sneak Attack" class ability could directly query how many Rogue levels you have to determine how many dice to roll for sneak attack.

## currentHP

Type: Number  
Editable: True  
Description: This is your current HP. This cannot be modified to be higher than maxHP as long as maxHP is set to a value. This will be set to maxHP whenever you fully heal.

## maxHP

Type: Number  
Editable: True  
Description: The maximum HP that you can have. This number should not change often and restricts how much healing you can receive. It is also the value that your currentHP will be set to whenever you fully heal.