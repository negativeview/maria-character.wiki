# Action Function

An Action function is a function that will get called when your character performs an action. These functions are callable as macros as long as this character is marked as your active character. They can also be called via `character.do('actionName', arguments)`.

Your action function will receive the following arguments:

## arguments

Type: String  
Description: A single string representing what the user typed after the macro name or a the second argument to `character.do`. It is up to you to split this whatever way you wish.