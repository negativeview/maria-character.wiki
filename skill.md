# Skill

Skills are things like "Acrobatics." They are common to have among D20 systems, though the list is often quite different.

## abilityScore

Type: [[AbilityScore|ability-score]] object.  
Editable: False  
Description: The Ability Score object that has been linked with this skill. If you take the value of the bonus for this skill the simple way, this AbilityScore modifier will have been added for you.

## isProficient

Type: Boolean  
Editable: True  
Description: Whether or not the user is proficient with this skill. Setting this value will modify the character's proficiencies array for you.

## modifier

Type: Number  
Editable: True  
Description: This is the number added to this particular skill after all others. This is intended for eventual Pathfinder support and should not be used in Fifth Edition.

## name

Type: String  
Editable: False  
Description: The full display name of this skill. For example, "Acrobatics."

## value

Type: Number  
Editable: False  
Description: This is the value you will read most of the time. If you are proficient in this skill and your system is 5E, your proficiency bonus will have already been added, as will the modifier from your Ability Score.