# Level Scene (Level.tscn)
<img width="5643" alt="Component Diagram" src="https://github.com/user-attachments/assets/7a2737c6-358f-4b3a-b10e-bd8d5ea4deb0" /> <br>

## Node List
Note: "Relevant Components" essentially means all of the inherited components that are referenced in the code. Thus, a stationary object's transform data that is never referenced by the player would not be considered relevant.

Name: Player
Type: CharacterBody2D
Relevant Components: Transform
Sub-Nodes: CollisionShape2D x2, AnimatedSprite2D
Dev Notes: Arrow Man character takes up a relatively small portion of his environmental collision box, so that he can move around during animations without changing the box's position. Collisions with hazards are detected by a much smaller square in the center of the environmental collision box. Emits signal to Level when changes

Name: GrappleNode
Type: StaticBody2D
Relevant Components: Transform
Sub-Nodes: Sprite2D x2, CollisionShape2D, Area2D
Dev Notes: Intangible hook point, Area2D contains a circular CollisionShape2D that sends entry and exit signals to the player script. Lights up graphic when player is inside Area2D.


Name: Spike
Type: StaticBody2D
Relevant Components: n/a
Sub-Nodes: CollisionShape2D, Sprite2D
Dev Notes: Simple triangular hitbox with a sprite. Sends signal to Player on hit

Name: Level
Type: Node2D
Relevant Components: n/a
Sub-Nodes: TileMapLayer, Player, Sprite2D
Dev Notes: Sprite2D is an arrow texture that points toward the gravity direction when receiving a signal from Player. TileMapLayer contains the tile data for a level, which includes all floors/walls/ceilings, GrappleNodes, and Spikes

Name: Menu
Type: VBoxContainer
Relevant Components: n/a
Sub-Nodes: An arbitrary number of Button nodes
Dev Notes: It's just a menu

Name:
Type:
Relevant Components:
Sub-Nodes:
Dev Notes:

Name:
Type:
Relevant Components:
Sub-Nodes:
Dev Notes: