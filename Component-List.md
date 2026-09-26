## Node2D 
This is the basic 2D node that's used as a parent for objects that need a position and rotation. It is provided by the engine.

## ColorRect 
This is a solid color UI element. It is used for simple backgrounds and is provided by the engine.

## Button
This is a clickable button to be placed in menus. It is provided by the engine.

## CharacterBody2D
This is a 2D physics body that represents a platformer character. It is provided by the engine.

## Area2D  
This is a 2D detection area that can signal when another object enters or exits it. It is provided by the engine.

## CollisionShape2D 
This is a node that used to define the collision shape used by a physics body or detection area. It is provided by the engine. 

## Sprite2D  
This displays a static 2D image on the screen. It is provided by the engine.

## AnimatedSprite2D
This displays a sequence of sprite frames as an animation. It is provided by the engine.

## TileMapLayer
This stores and draws the tiles that make up a level. It is provided by the engine.
 
## StaticBody2D 
This is a physics body that remains in place while other bodies can collide with it. It is provided by the engine.

## Label
This is a GUI element that displays text on the screen. It is provided by the engine.

## HSlider  
This is a horizontal slider used to select a value within a range. It is provided by the engine.

## player.gd
This is a script that controls Arrow Man’s input, movement, gravity direction, dashing, grappling, collisions, and animation state. It is not provided by the engine.

## level.gd
This is a script that controls level-wide behavior, including loading the selected level, restarting after death, tracking keys, and showing the pause or completion popups. It is not provided by the engine.

## grapple_node.gd
This is a script that controls a Grapple Node’s visual state and notifies the player when they enter or leave the node’s hook radius. It is not provided by the engine.

## spike.gd
This is a script that handles spike collisions and signals when the player touches a spike. It is not provided by the engine.

## goal.gd
This is a script that handles the level goal and signals the level when the player reaches it after obtaining any keys needed for level completion. It is not provided by the engine.

## trampoline.gd
This is a script that applies a force to the player when they land on a trampoline. It is not provided by the engine.

## title.gd
This is a script that handles input on the title screen and sends the player to level select, settings, or exits the game. It is not provided by the engine.

## settings.gd
This is a script that handles changes to the game's settings in the settings menu like volume-slider changes. It is not provided by the engine.

## level_select.gd 
This is a script that handles the level select screen. It is not provided by the engine.

## pause.gd
This is a script that controls the pause popup. It is not provided by the engine.

## level_complete.gd
This is a script that controls the level-complete popup. It is not provided by the engine.

## VBoxContainer
This is a node that vertically arranges UI elements.