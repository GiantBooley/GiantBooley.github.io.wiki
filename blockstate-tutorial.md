# Blockstate examples
## the same model for every block property (dirt)
blank quotes for selector means every for property of the block
```
{
    "variants": {
        "": {
            "model": "block/dirt"
        }
    }
}
```
## rotational block (orange glazed terracotta)
y means y rotation
```
{
    "variants": {
        "facing=north": {"model": "block/orange_glazed_terracotta"},
        "facing=east": {"model": "block/orange_glazed_terracotta", "y": 90},
        "facing=south": {"model": "block/orange_glazed_terracotta", "y": 180},
        "facing=west": {"model": "block/orange_glazed_terracotta", "y": -90}
    }
}
```
## random models
square brackets are arrays which can have multiple models and one is selected at random
```
{
    "variants": {
        "": [
            {"model": "block/stone1"},
            {"model": "block/stone2"},
            {"model": "block/stone3"},
            {"model": "block/stone4"},
            {"model": "block/stone5"},
            {"model": "block/stone6"},
            {"model": "block/stone7"},
            {"model": "block/stone8"}
        ]
    }
}
```
## model with random rotation for button facing north and on the ceiling
commas mean and
```
{
   "variants": {
        "face=ceiling,facing=north": [
            {"model": "block/stone_button"},
            {"model": "block/stone_button", "y": 90},
            {"model": "block/stone_button", "y": 180},
            {"model": "block/stone_button", "y": -90}
        ]
    }
}
```
## model that rotates for each number candle
```
{
    "variants": {
        "candles=1": {
            "model": "block/grindstone"
        },
        "candles=2": {
            "model": "block/grindstone",
            "y": 90
        },
        "candles=3": {
            "model": "block/grindstone",
            "y": 180
        },
        "candles=4": {
            "model": "block/grindstone",
            "y": -90
        }
    }
}
```
## trailing comma error (dead bubble coral fan)
x means x rotation
```
{
    "variants": {
        "facing=up": {
            "model": "block/dead_bubble_coral_fan"
        },
        "facing=down": {
            "model": "block/dead_bubble_coral_fan",
            "x": 180, <--------ERROR HERE
        },
        "facing=north": {
            "model": "block/dead_bubble_coral_wall_fan"
        },
        "face=east": {
            "model": "block/dead_bubble_coral_fan" <-------MISSING COMMA
            "y": 90
        },
        "face=south": {
            "model": "block/dead_bubble_coral_fan",
            "y": 180
        },
        "face=west": {
            "model": "block/dead_bubble_coral_fan",
            "y": -90
        }, <------------ERROR HERE
    }
}
```
## uvlock (oak stairs)
when uvlock is set to true then the uv doesnt rotate with the block
```
{
    "variants": {
        "half=bottom,facing=north": {"model": "block/oak_stairs",           "uvlock": true},
        "half=bottom,facing=east": {"model": "block/oak_stairs",  "y": 90,  "uvlock": true},
        "half=bottom,facing=south": {"model": "block/oak_stairs", "y": 180, "uvlock": true},
        "half=bottom,facing=west": {"model": "block/oak_stairs",  "y": -90, "uvlock": true},
        "half=top,facing=north": {"model": "block/oak_stairs", "x": 180,           "uvlock": true},
        "half=top,facing=east": {"model": "block/oak_stairs",  "x": 180, "y": 90,  "uvlock": true},
        "half=top,facing=south": {"model": "block/oak_stairs", "x": 180, "y": 180, "uvlock": true},
        "half=top,facing=west": {"model": "block/oak_stairs",  "x": 180, "y": -90, "uvlock": true}
    }
}
```