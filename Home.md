# Enemies

There are two enemies in this game, Squares and Circles. There are however multiple types of each enemy

### Squares

All squares can be defeated by activating the player invincibility mode (mousedown on desktop/invincibility button on mobile) and running into them.

## List of squares
1. Square
    1. This is the standard square enemy. It moves across the screen diagonally until it hits a wall. When a wall is hit it bounces off and moves in the opposite direction.
2. TrackingSquare
    1. This square follows the player by drawing a line between itself and the player and moves across that line at a set speed. 
    2. This square moves more slowly than the player and is thus easily avoidable (unless these squares are grouped).
    3. When the player activates invincibility mode these squares run away which makes them more difficult to hit.
    4. **Design Tip!** The tracking algorithm used by these squares is robotic in nature and can be manipulated to group squares together. This behavior can be interesting in level design as you could have only 1 circle and 20 tracking squares, but still the level would be beatable.
3. FastSquare
    1. This square moves exactly as a standard square but is twice the size and moves much faster than the player. 
    2. **Design Tip!** Use these squares sparingly as they can be difficult/impossible to avoid if there are multiple enemies on the screen.
4. LaserSquare
    1. This square has lasers rotating around its center that kill the player on contact. 
    2. This square moves exactly as the standard square but bounces 50px before it hits the wall. This prevents the player from being trapped by the lasers.
    3. **Design Tip!** Because these squares bounce 50px before they hit the wall, and because you are always trapped between two laser projected by these squares, the player cannot survive if they are larger than 50px. This could make a level with lots of circles interesting if you coupled them with something like tracking squares that could block the player from reaching the laser square.


### Circles




# Level Building

Level definitions are stored in `scripts/levelDefs.js`

This file contains an object named `levelDefs` containing objects describing each level.

### Level Object Structure

```javascript
    {
        "LevelName" : {
            levelUpText: "Text to be displayed when level is beaten",
            enemies: [{
                "class": "Circle",
                "quanity": 0,
            },
            {
                "class": "AlternatingSizeCircle",
                "quanity": 0
            },
            {
                "class": "Square",
                "quanity": 0
            },
            {
                "class": "TrackingSquare",
                "quanity": 0
            },
            {
                "class": "FastSquare",
                "quanity": 0
            },
            {
                "class": "LaserSquare",
                "quanity": 0
            }
        ]
        }
    }
```

### Example Level

The below object when inserted into the `levelDefs` object will yield a level containing 2 circles, 5 alternating size circles, 0 squares, 0 tracking squares, 6 fast squares, and 0 laser squares.

```javascript
    {
        "7" : {
            levelUpText: "level 7 has been beaten",
            enemies: [{
                "class": "Circle",
                "quanity": 2,
            },
            {
                "class": "AlternatingSizeCircle",
                "quanity": 5
            },
            {
                "class": "Square",
                "quanity": 0
            },
            {
                "class": "TrackingSquare",
                "quanity": 0
            },
            {
                "class": "FastSquare",
                "quanity": 6
            },
            {
                "class": "LaserSquare",
                "quanity": 0
            }
        ]
        }
    }
```
