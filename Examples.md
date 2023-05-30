Here are some examples of various cards

***
# Random Card
This is the code for the random card from the unused mystery deck, It randomly switches between the main deck cards, or a normal card on play.
```lua
x = random(0, 10)

if x == 0 then
	card.title = "+4"
	match.drawPool = match.drawPool + 4
	card.number = -2
elseif x == 1 then
	card.title = "+2"
	match.drawPool = match.drawPool + 2
	card.color = random(0, 4);
	card.number = -3
elseif x == 2 then
	card.title = "Skip"
	card.sprite = 0
	match.skip = true
	card.number = -4
elseif x == 3 then
	card.title = "Flip"
	card.sprite = 1
	match.playForwards = not match.playForwards
	card.number = -5
elseif x == 4 then
	card.title = "Random"
	card.sprite = 3
	match.drawPool = match.drawPool + random(3, 6)
	card.color = random(0, 4);
	card.number = -6
else
	n = random(0, 10)
	card.title = tostring(n)
	card.number = n
	card.color = random(0, 4)
end
```

_Note: setting the card number negative allows the cards to stack properly in-game, this isn't needed for normal cards as its handled by the card editor_

***
# Discard all but two
This is code for the "Last Stand" card in the Quatro! Advanced deck, Which will remove all but two cards from each player.
```lua
p = players.count - 1
for i=0, p do
  c = players[i].cardCount
  c = c - 3
    for o=0, c do
      players[i].discard(0)
    end
end
```
_Note: this card only discards the first card in the players hand "0", as discarding the other way would cause an "index error" which would be consumed during playtime._