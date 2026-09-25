# Title Scene (Title.tscn)
<img height="1140" alt="Page 2" src="https://github.com/user-attachments/assets/1320fbcc-07cc-4ffc-a443-923b11508ad5" /> <br>
# Settings Scene (Settings.tscn)
<img width="1620" height="1600" alt="Page 3" src="https://github.com/user-attachments/assets/ca4f3f7e-f4d9-45c0-ab04-f5456e20efba" /> <br>
# Level Select Scene (Level_Select.tscn)
<img width="1620" height="1780" alt="Page 4" src="https://github.com/user-attachments/assets/b99eb7d5-0f5b-40b2-9af3-7951e222e21c" /> <br>
# Level Complete Popup Scene (Level_Complete.tscn)
<img width="1620" height="1399" alt="Page 5" src="https://github.com/user-attachments/assets/18c66dee-cabf-49d0-93a6-1245aca92ad6" /> <br>
# Pause Popup Scene (Pause.tscn)
<img width="1620" height="1098" alt="Page 6" src="https://github.com/user-attachments/assets/63491609-d5c6-4da1-88fd-12913aabf62a" /> <br>

# Level Scene (Level.tscn)
<img height="4720" alt="Page 1" src="https://github.com/user-attachments/assets/3dfc1eac-4a0c-47c7-8ef7-658984ba5a62" /> <br>

## Node List
Note: "Relevant Components" essentially means all of the inherited components that are referenced in the code. Thus, a stationary object's transform data that is never referenced by the player would not be considered relevant.

### Player
Type: CharacterBody2D<br>
Relevant Components: Transform<br>
Sub-Nodes: CollisionShape2D x2, AnimatedSprite2D<br>
Dev Notes: Arrow Man character takes up a relatively small portion of his environmental collision box, so that he can move around during animations without changing the box's position. Collisions with hazards are detected by a much smaller square in the center of the environmental collision box. Emits signal to Level when changes<br>

### GrappleNode
Type: StaticBody2D<br>
Relevant Components: Transform<br>
Sub-Nodes: Sprite2D x2, CollisionShape2D, Area2D<br>
Dev Notes: Intangible hook point, Area2D contains a circular CollisionShape2D that sends entry and exit signals to the player script. Lights up graphic when player is inside Area2D.<br>


### Spike
Type: StaticBody2D<br>
Relevant Components: n/a<br>
Sub-Nodes: CollisionShape2D, Sprite2D<br>
Dev Notes: Simple triangular hitbox with a sprite. Sends signal to Player on hit<br>

### Goal
Type: Sprite2D<br>
Relevant Components: n/a<br>
Sub-Nodes: CollisionShape2D<br>
Dev Notes: Signals to level when the player enters the CollisionShape<br>

### Level
Type: Node2D<br>
Relevant Components: n/a<br>
Sub-Nodes: TileMapLayer, Player, Sprite2D<br>
Dev Notes: Sprite2D is an arrow texture that points toward the gravity direction when receiving a signal from Player. TileMapLayer contains the tile data for a level, which includes all floors/walls/ceilings, GrappleNodes, Spikes, and a Goal<br>

### Menu
Type: VBoxContainer<br>
Relevant Components: n/a<br>
Sub-Nodes: An arbitrary number of Button nodes<br>
Dev Notes: It's just a menu<br>