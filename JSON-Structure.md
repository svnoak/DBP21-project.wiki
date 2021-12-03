Subject to change
Every title is their own JSON file.

### Monster
```
{
id - ID of monster
json - json for sprite
sprite - spritesheet of monster
name - name of monster
level - level once monster can appear
health - health of monster
damage - damage monster does to player
speed - speed of monster
weapon - id of weapon that monster has (or null)
}
```

### Character
```
{
id - id of player
name - name of character
json - json for sprite
sprite - spritesheet of character
level - current level
health - current health
damage - damage player does to monsters
speed - player speed
weapon - weapon player is having (id or null)
coins - coins player has
history - history of which level was finished before player dies
high score
inventory: id of items
}
```

### User
```
{
id - userID
username
password
email
avatar - player avatar path
}
```

### Items
```
{
id - itemID
json - json for sprite
sprite - spritesheet of items
type - weapon/ability/skill/potion
name - name of item
level - minimum level when item is available
health: + / - / null
damage: + / - / null
speed: + / - / null
usage:  always on / one time usage
cooldown
}
```

### Level options
```
{
level - option for the 
monsters - array of monster ids and amount
items - array of items and amount of items that spawn
background-image - background image of level
}
```

### Shop
```
{
id - id of item
price - price of item
}
```

### Leaderboard
```
{
spelarid
namn
avatar
highscore
}
```