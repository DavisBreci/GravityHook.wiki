## Node2D
**Engine-provided:** Yes  
A basic 2D node used as a parent for objects that need a position and rotation in the level, such as the level itself.

## ColorRect
**Engine-provided:** Yes  
A rectangular UI element filled with a solid color. It is used for simple menu backgrounds, panels, and overlays.

## Button
**Engine-provided:** Yes  
A standard clickable UI button. It can also be selected with keyboard or controller input and sends a signal when pressed.

## CharacterBody2D
**Engine-provided:** Yes  
A 2D physics body designed for player-controlled movement. Arrow Man uses it for movement, collision checks, and gravity-based motion.

## Area2D
**Engine-provided:** Yes  
A 2D detection area that can report when another object enters or exits it. It is used for interactions such as grapple ranges, goals, and collectibles.

## CollisionShape2D
**Engine-provided:** Yes  
Defines the collision shape used by a physics body or detection area. Different shapes are used for the player, hazards, grapple ranges, and level objects.

## Sprite2D
**Engine-provided:** Yes  
Displays a static 2D image in the game world. It is used for objects such as tiles, spikes, keys, and grapple-node graphics.

## AnimatedSprite2D
**Engine-provided:** Yes  
Displays a sequence of sprite frames as an animation. It is used for Arrow Man’s idle, movement, and gravity-transition animations.

## TileMapLayer
**Engine-provided:** Yes  
Stores and draws the tiles that make up a level. It is used for the level’s walls, floors, ceilings, and other terrain.

## StaticBody2D
**Engine-provided:** Yes  
A physics body that remains in place while other bodies can collide with it. It is used for stationary objects such as spikes, grapple nodes, and trampolines.

## Label
**Engine-provided:** Yes  
Displays text on the screen. Labels are used for menu text, level names, instructions, and other interface information.

## TextureButton
**Engine-provided:** Yes  
A button that uses images for its normal, hovered, and pressed appearances. It is used for menu buttons that need a custom visual style.

## VBoxContainer
**Engine-provided:** Yes  
A UI container that automatically arranges its child controls in a vertical column. It can be used to keep menu buttons evenly spaced.

## HSlider
**Engine-provided:** Yes  
A horizontal slider used to select a value within a range. It is used in the settings menu for audio-volume controls.

## player.gd
**Engine-provided:** No  
Controls Arrow Man’s input, movement, gravity direction, dashing, grappling, collisions, and animation state.

## level.gd
**Engine-provided:** No  
Controls level-wide behavior, including loading the selected level, restarting after death, tracking keys, and showing the pause or completion popups.

## grapple_node.gd
**Engine-provided:** No  
Controls a Grapple Node’s active range and visual state. It notifies the player when they enter or leave the node’s hook radius.

## spike.gd
**Engine-provided:** No  
Handles spike interactions and reports when the player touches a spike.

## goal.gd
**Engine-provided:** No  
Handles the level goal and signals the level when the player reaches it after meeting the level’s requirements.

## trampoline.gd
**Engine-provided:** No  
Applies a force to the player when they land on a trampoline, allowing them to launch in the appropriate direction.

## title.gd
**Engine-provided:** No  
Handles input on the title screen and sends the player to level select, settings, or exits the game.

## settings.gd
**Engine-provided:** No  
Handles settings-menu input, including volume-slider changes and returning to the title screen.

## level_select.gd
**Engine-provided:** No  
Handles level-button input and loads the level selected by the player.

## pause.gd
**Engine-provided:** No  
Controls the pause popup. It allows the player to resume the current level or return to level select.

## level_complete.gd
**Engine-provided:** No  
Controls the level-complete popup. It lets the player continue to the next level, retry the current level, or return to level select.