Here are some examples of various cards

***
# Random Card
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