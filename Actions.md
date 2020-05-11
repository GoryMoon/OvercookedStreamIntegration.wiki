# Actions
The options for the actions and the defaults can be found below

## Drop item
Drops the item the players are holding on the spot
```json
{
    "type": "drop_item"
}
```

## Throw item
Throws the item the players are holding forwards of the player direction
```json
{
    "type": "throw_item"
}
```

## Move
Randomly moves the player (the defaults are pretty good)

`van*` is the van you move between the maps
```json
{
    "type": "switch_items",
    "playerMin": 0.0,
    "playerMax": 1.5,
    "vanMin": 1.5,
    "vanMin": 3
}
```

## Switch location
Switches the location of the players
```json
{
    "type": "switch_location"
}
```

## Switch items
Switches the items the players are holding
```json
{
    "type": "switch_items"
}
```