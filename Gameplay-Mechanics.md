## Buttons - Default Mappings (Playstation controller)
* UP - DPAD UP
* DOWN - DPAD DOWN
* LEFT - DPAD LEFT
* RIGHT - DPAD RIGHT
* JUMP - CROSS
* DASH - SQUARE
* HOOK - R1
* PAUSE - START
* RESET - SELECT

## Movement/Physics Interactions
<img width="2880" alt="image" src="https://github.com/user-attachments/assets/04590f9b-6890-48ff-8ee4-f5badb5c7100" /> <br>
* At all times, there exists a gravity direction arrow that can point toward any cardinal direction
* The player will always "fall" (accelerate) along the gravity direction
* The player may only move perpendicular to the gravity direction
* The player may "dash" to increase the default movement speed by holding the "DASH" button
* The player is considered to be grounded if they are in contact with a surface pointed at by the gravity direction (surface normal antiparallel to gravity vector). Otherwise, the player is considered to be "airborne"
* While grounded, the player may invert the gravity direction by pressing the "JUMP" button (after which they will begin falling along the new gravity direction)
* If the player collides with surface at a less-than 25.842-degree angle of incidence, gravity direction will point toward the new surface. This enables players to "walk around corners" among other things.
* While airborne and within the radius of a Grapple Node, the player may initiate and maintain a fixed radius tether to the center of the Node by pressing and holding the "HOOK" button.
* While hooked to a Grapple Node, the player will swing naturally, although the player is not restricted from moving regularly in order to create a bigger or smaller swing.
* Releasing the "HOOK" button while hooked, or exiting the radius of the Node, will release the hook.
* Becoming grounded will release the hook
* If the player's hurtbox contacts a spike, the player will die and restart the level
* If the player contacts the goal, movement is halted and the victory screen will show
* If the player presses the "RESET" button during a level, the level, player, and timer are reset.

## Timer
* When a level starts, a timer begins counting upward
* The player's best time is recorded for each level
* The timer is reset to 0.00 when a level is restarted
* When the player contacts the goal, the timer is stopped and the level's time record is updated

## Menus
* Player input begins being polled when the title screen is loaded
* The player may navigate menus with the mouse or the movement keys (arrow keys or wasd)
* The player may select items from menus with left click or the "JUMP" button
* Pressing the "PAUSE" button while in a level will halt character movement, pause the timer, and show the pause menu
* In the level select menu, the best time for each completed level is displayed
## Menu Concept Images
### Title
<img width="444" alt="image" src="https://github.com/user-attachments/assets/06b5245e-1918-4e32-bd8f-ddc2b872065b"/> <br>
### Settings
<img width="900" alt="image" src="https://github.com/user-attachments/assets/cd32b74f-5bb8-40d8-a6de-461f80e541ff" /> <br>
### Level Complete
<img width="900"  alt="image" src="https://github.com/user-attachments/assets/fe659f30-6204-42e4-aa54-71d85652cb22" /> <br>
### Level Select
<img width="900" alt="image" src="https://github.com/user-attachments/assets/7c4fbcde-a511-49ea-8360-79733897b913" /> <br>
### Pause
<img width="900" alt="image" src="https://github.com/user-attachments/assets/096c8a7a-f52e-4b1b-a125-31e3a39c7f21" /> <br>

