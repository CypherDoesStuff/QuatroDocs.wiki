Sometimes, using the basic nodes isn't enough. Here comes the custom node.

The custom node allows you to use lua to directly program card logic. The lua implementation uses the moonsharp library.
You can find all custom methods and variables on [the api page](https://github.com/CypherDoesStuff/QuatroDocs/wiki/The-lua-Api)

## Some notes:
The draw pool dictates how many cards a player will draw on their turn, if a player starts their turn and the draw pool is greater than 0, the player will draw that amount of cards.

The draw protection value determines if a card can defend from incoming cards to draw. For example the defense card is simply a colorless card with draw protection set to true.
