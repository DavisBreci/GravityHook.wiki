# Scene Diagram
<img width="730" height="390" alt="Blank diagram" src="https://github.com/user-attachments/assets/3c6f0c8c-739d-4fa3-8ac4-b1d527af2106" />

***

# Scene List
## Title (title.tscn)
* The title scene will allow the user to choose to proceed to level selection, settings, or to quit the application.
* Outgoing Transitions:
  * TO Level Select when "PLAY" pressed
  * TO Settings when "SETTINGS" pressed
* Game Objects:
  * Texture Button
  * Texture (logo)
  * Label
* Comments:
  * N/A
## Settings (settings.tscn)
* The settings scene will allow the user to modify different game settings including resolution and audio levels.
* Outgoing Transitions:
  * TO Title when "BACK" pressed
* Game Objects:
  * Texture Button
  * Label
* Comments:
  * N/A
## Level Select (level_select.tscn)
* The level select scene will allow the user to select the level that they want to play.
* Outgoing Transitions:
  * TO Level when level is selected
  * TO Title when "BACK" pressed
* Game Objects:
  * Texture Button
  * Label
* Comments:
  * N/A
## Level (level.tscn)
* The level scene will be the main scene for gameplay.
* Outgoing Transitions:
  * TO Pause Popup when pause button pressed
  * TO Level Complete Popup on level completed
  * TO Level (itself) when level restarted
* Game Objects
  * 
* Comments:
  * N/A