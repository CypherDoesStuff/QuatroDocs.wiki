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
|match.askColors()|Asks the current player for a color|int|
|match.askPlayers(bool "include current")|Asks the current player for a player|int|

_Note: `askColors()` and `askPlayers()` will pause execution until they return a value_

The match class also has some convenience methods to simplify basic tasks

| Syntax      | Description |
| ----------- | ----------- |
|match.draw(int "amount")|Add cards to draw|
|match.skipPlayer([Optional] int "players")|Skip the next players turn|

match.skipPlayer now allows skipping multiple players.

Skip all other players example:
`match.skipPlayer(players.count - 1)` 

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

### players

A container with all match players

| Syntax      | Description | Value |
| ----------- | ----------- |------ |
| players.count | The amount of players | int |
| players.current | The current player index | int |
| players[int] | Gets player by index | player |

_Note: players is an iterator, so you can loop over all players with:_
```lua
for p in players do
  --do something with player
end
```

### player

Access player variables or methods.

| Syntax      | Description | Value |
| ----------- | ----------- |------ |
| .hasTurn | If player has current turn | bool |
| .cardCount | Get count of players hand | int |
| .canPlayCard(int "index") | Check if card can be played by index | bool |
| .isDefenseCard(int "index") | Check if card is defensive by index | bool |
| .hasDefenseCard(int "index") | Check if player has defense card in hand | bool |
| .draw(int "amount", bool "notify") | Draw cards do this player, Optionally show draw numbers | void |
| .swapHands(int "index") | Swap the players hand with another players | void |

| Syntax      | Description |
| ----------- | ----------- |
| .draw(int "amount") | Draw directly to player |
| .clearHand() | Clear players hand |
| .discard(int "index") | Discard card from hand by index |

A small example for usage is

`x = players[0].cardCount` 
Which will return the amount of cards the first player in the match has.

### global variables

The Api gives you access to a table for global variables, a quick example:
`globalVars["exampleVarName"] = 0`

***

You can find the values for each sprite and color [here](https://github.com/CypherDoesStuff/QuatroDocs/wiki/Colors-and-Sprites)
