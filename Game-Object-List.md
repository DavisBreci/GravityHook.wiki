Note: "Relevant Components" essentially means all of the inherited components that are referenced in the code. Thus, a stationary object's transform data that is never referenced by the player would not be considered relevant.

## Player (Non-Prefab)
Type: CharacterBody2D<br>
Relevant Components: Transform<br>
Sub-Nodes: CollisionShape2D x2, AnimatedSprite2D<br>
Dev Notes: Arrow Man character takes up a relatively small portion of his environmental collision box, so that he can move around during animations without changing the box's position. Collisions with hazards are detected by a much smaller square in the center of the environmental collision box. Emits signal to Level when changes<br>

## GrappleNode (Prefab)
Type: StaticBody2D<br>
Relevant Components: Transform<br>
Sub-Nodes: Sprite2D x2, CollisionShape2D, Area2D<br>
Dev Notes: Intangible hook point, Area2D contains a circular CollisionShape2D that sends entry and exit signals to the player script. Lights up graphic when player is inside Area2D.<br>


## Spike (Prefab)
Type: StaticBody2D<br>
Relevant Components: n/a<br>
Sub-Nodes: CollisionShape2D, Sprite2D<br>
Dev Notes: Simple triangular hitbox with a sprite. Sends signal to Player on hit<br>

## Goal (Prefab)
Type: Sprite2D<br>
Relevant Components: n/a<br>
Sub-Nodes: CollisionShape2D<br>
Dev Notes: Signals to level when the player enters the CollisionShape<br>

## Level (Non-Prefab)
Type: Node2D<br>
Relevant Components: n/a<br>
Sub-Nodes: TileMapLayer, Player, Sprite2D<br>
Dev Notes: Sprite2D is an arrow texture that points toward the gravity direction when receiving a signal from Player. TileMapLayer contains the tile data for a level, which includes all floors/walls/ceilings, GrappleNodes, Spikes, and a Goal<br>

## Menu (Non-Prefab)
Type: VBoxContainer<br>
Relevant Components: n/a<br>
Sub-Nodes: An arbitrary number of Button nodes<br>
Dev Notes: It's just a menu<br>

## Trampoline (Prefab)
Type: StaticBody2D <br>
Relevant Components: Transform <br>
Sub-Nodes:  Area2D, CollisionShape2D, Sprite2D <br>
Dev Notes: Applies force to player upon contact <br>

## Key (Prefab)
Type: StaticBody2D <br>
Relevant Components: Transform <br>
Sub-Nodes: Area2D, Sprite2D <br>
Dev Notes: Collected by player to unlock goal <br>

