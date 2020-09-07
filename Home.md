# Enemies

There are two enemies in this game, Squares and Circles. There are however multiple types of each enemy

## Squares

All squares can be defeated by activating the player invincibility mode (mousedown on desktop/invincibility button on mobile) and running into them.

### List of squares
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
    4. Only one of these squares should be used per level.


## Circles

Circles can be defeated by running into them when the player's size is larger than the targeted circle.

### List of Circles
1. Circles
    1. The standard circle. It moves across the screen diagonally until it hits a wall. When a wall is hit it bounces off and moves in the opposite direction.
2. AlternatingSizeCircle
    1. Moves exactly like the Circle. This circle grows and shrinks however. The player can only eat this circle when it's smaller than the player.
    2. **Design Tip** The power up "edible detector" allows the player to see exactly when this circle can be eaten, which could encourage player to used different types of power ups.


# Power Ups

When moving to a new level (or upon retrying a level) a player can choose one power up to use during the level. All levels will have the Invincibility power up

## Invincibility 

* This is the main power up of the game and the player can only defeat squares while it's activated. 
* The player must eat other circles to fill their invincibility meter in order to kill squares.
* Several other power ups are only active when this power up is active. 
* Activated when the player clicks and holds the mouse (circle in lower corner of screen on mobile).
* When active the player will see their invincibility and score drain as they use it. 
* While active the player will turn green if the invincibility meter is not empty. Red if it is.
* Also note that while invincibility is active the player cannot interact with any circles.

### Speed Boost

* Active at all times.
* Increases the players speed.
* **Design Tip** fast squares can be more easily dealt with using this power up. So if won't to encourage the player to use this power up over another try incorporating some fast squares

### Circle Magnet

* Only active when player successfully activates invincibility.
* Pulls all circles that can be eaten closer to the player
* If the player shrinks below the required size ( or the circle grows ) to eat the circle then the circle returns to it's original trajectory. 

### Square Repellent

* Only active when player successfully activates invincibility.
* Moves all squares away from player.
* **Design Tip** This power up requires the player to use more of their invincibility meter, so be sure to include plenty of circles for the player to eat if you want to encourage its use in a level.

### Edible Detector

* Only active when player successfully activates invincibility.
* Plays a pulse animation around each circle on the screen that can be defeated by the player.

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

