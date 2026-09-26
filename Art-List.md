# Visual Assets
## Arrow Man (Player)
<img height="200" alt="ArrowGuy" src="https://github.com/user-attachments/assets/39e09259-a6b2-472e-8e56-a97f0667b586"/><br>
* Description: Arrow Man is an anthropomorphic arrow (pointing in the current direction of gravity) that sports a backwards baseball cap. Arrow Man's sprites are animated and his animation frames are stored in a sprite sheet unless otherwise specified.
* Animation sequences:
  * Idle: Arrow Man bounces in place.
  * Walking: Basic four-frame walk cycle with contact, down, passing, and up frames. Arrow Man's cap bounces off their head on the up frame and returns to its place in the following contact frame.
  * Walking onto a wall: This animation is done via in-engine tweening. Arrow Man will lift off the ground, rotate 90° to face the wall he's walking on to, and then fall in accordance with the new direction of gravity.
* Format: PNG RGBA
* Comments N/A

## Wall/Floor Tile Sprite (WallSprite)
* Description: This will be a static metal block sprite that corresponds to the generic, non-interactive tiles that compose the level's terrain.
* Format: PNG RGBA
* Comments: N/A

## Grapple Node Sprite (GrappleNode)
<img width="256" height="256" alt="Tiles" style="image-rendering: pixelated;" src="https://github.com/user-attachments/assets/23074c4b-86ef-4c1a-8ce5-8c144119adbc" /> <br>
* Description: This will be an interactive metal block that Arrow Man can use his grappling hook on. It contains a blue ring that lights up when Arrow Man is within range. Its animation frames will be stored in a sprite sheet.
* Format: PNG RGBA
* Comments: N/A

## Spike Sprite (Spike)
* Description: This will be a static sprite that looks like an upward-pointing spike.
* Format: PNG RGBA
* Comments: N/A

## Trampoline Sprite (Trampoline)
* Description: This will be a static sprite that looks like a springboard.
* Format: PNG RGBA
* Comments: It should probably look similar to the trampolines/springs in Mario games.

## Key
<img width="421" height="384" alt="Illustration 20260925" src="https://github.com/user-attachments/assets/e4661271-e180-46df-83a2-a45c35414456" /> <br>
* Description: This is a static sprite that looks like a key.
* Format: PNG RGBA
* Comments: N/A

## Goal
* Description: This will be an animated sprite of a portal. Its animation frames will be stored in a sprite sheet.
* Format: PNG RGBA
* Comments: Should change hue depending on whether or not you've gotten the key(s) for the level.

## GravityHook Logo (Logo)
* Descrption: This will be block text that reads "GravityHook." TO be used on menu against a solid background.
* Format: PNG RGBA
* Comments: Most menu graphics will consist of solid rectangles, which will be done in-engine rather than through art assets.

# Audio Assets

## Title Music (Main theme)
[GravityHook.wav](https://github.com/user-attachments/files/32572142/GravityHook.wav) <br>
* Description: This will be the song that plays on the main menu, settings, and level select screens.
* Type: Music
* Format: WAV, 44.100 kHz, 16-bit, 1411 kbps
* Comments: Should sound heroic and Follin-esque.

## Level Music (Level Theme)
* Description: This is the song that plays during levels.
* Type: Music
* Format: WAV, 44.100 kHz, 16-bit, 1411 kbps
* Comments: It should be somewhat laid-back, not drowning out the sound effects.

## Goal Reached Jingle (Victory Theme)
* Description: This will be a brief fanfare that plays when the player completes a level.
* Type: Music
* Format: WAV, 44.100 kHz, 16-bit, 1411 kbps
* Comments: It should incorporate motifs from the main theme.

## Grapple Node Activation SFX
* Description: This will be the sound that plays when Arrow Man enters the grappling radius of a grapple node.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: "VWOOM"

## Jump SFX
* Description: This will be the sound that plays when the player jumps off the ground.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: High-pitched "boing" sound.

## Walk SFX
* Description: These will be the sounds that play when the Arrow Guy walks on a surface.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: N/A

## Landing SFX
* Description: Plays when Arrow Guy makes contact with the ground after reversing gravity by jumping.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: "THUD"

## Gravity Direction Change SFX
* Description: This will be the sound that plays when the player changes gravity for any reason.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: "WOOSH"

## Trampoline Bounce SFX
* Description: This will be the sound that plays when Arrow Guy bounces off a trampoline.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: It should be a lower-pitched "boing" sound than the jump SFX.

## GravityHook Engage
* Description: This will be the sound that plays when the player grapples to a node.
* Type:  SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: It should sound like activating a lightsaber.

## GravityHook Disengage
* Description: This will be the sound that plays when the player releases their grappling hook.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: It should sound like deactivating a lightsaber.

## Key Obtained SFX
* Description: This will be the sound that plays when the player obtains a key.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: It might sound like collecting a coin in Mario.

## Death SFX
* Description: This will be the sound that plays when the player falls on spikes.
* Type: SFX
* Format: WAV PCM, 48 kHz, 24-bit, mono, 1152 kbps
* Comments: It shouldn't be overbearing because players might die frequently.