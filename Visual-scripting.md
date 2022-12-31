Quatro uses visual scripting to handle custom deck creation. You can place different "blocks" to add different behaviors.

In the card editor there are two event blocks, OnTurn and OnPlay

***

### OnTurn 
Runs any blocks inside it when a player starts a turn.

### OnPlay
Runs any blocks inside it when the card is played.


***


Dragging blocks inside OnTurn and OnPlay will execute the block in order from top to bottom.

Note: _All blocks are substitutes for lua code, and are converted under the hood._