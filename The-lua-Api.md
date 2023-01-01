## Globals

### random(min, max)

a wrapper for the Unity Random.Range(); method.
returns an integer.

***

### getVar(key)

returns the value of a card variable.

***

### setVar(key, value)

sets the value of a card variable.

***

### match

Access or modify the current match variables.

| Syntax      | Description | Value |
| ----------- | ----------- |------ |
|match.drawPool|Modify the match drawPool| int |
|match.skip|Will the next player be skipped| bool |
|match.playForwards| The direction of gameplay | bool |
|match.turn()| Gets the current turn| int |

The match class also has some convenience methods to simplify basic tasks

| Syntax      | Description |
| ----------- | ----------- |
|match.Draw(int)|Add cards to draw|
|match.SkipPlayer()|Skip the next players turn|

***

### card

Access or modify the cards variables.

| Syntax      | Description | Value |
| ----------- | ----------- |------ |
|card.number|The card number| int |
|card.color|The card color| int |
|card.title|The card title| string|
|card.sprite|The index of the cards icon|int|
|card.drawProtection|Can the card be played to prevent drawing|bool|

You can find the values for each sprite and color [here](https://github.com/CypherDoesStuff/QuatroDocs/wiki/Colors-and-Sprites)
