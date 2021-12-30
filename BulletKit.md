
``BulletKit``s hold data that the bullets work with.  These values can be changed during gameplay and will immediately affect every bullet in that kit.
# BasicKit
Base kit.  Inherited by other kits.
## Properties
| Type | Property | Description |
|-|-|-|
| Material | material | The shader script for picking out the required bullet from the spritesheet. |
| float | texture_width | The width of the spritesheet.  This has to be set manually and should be the width of the spritesheet you provided. |
| float | fade_time | How many frames the bullet should take to fully fade in when spawned. |
| bool | collisions_enabled | Whether or not the bullets should interact with the player.  Should be on for bullets but for particles like graze should be off. |
| int | collision_layer | What layers the bullets should be on.  With default configuration should be only active on layer 2. |
| int | collision_mask | Ignore.  Use for if bullets need to check collision themselves.  Unused in provided kits and needs C++ modifications to enable. |
| Shape2D | collision_shape | The shape that the bullets in the kit should take.  By default it is a circle.  Configured so a radius of 1 fully extends to the edge of the sprite. |
| Rect2 | active_rect | The bounds for when the bullets should despawn if it leaves, relative to the given origin point. |
| float | time_scale| The speed the bullets in the kit run at.  e.g, setting it to 0.5 will slow time down by half. |
| Dictionary | data | Additional custom data that the bullets automatically inherit.  Note this data is not stored in the individual bullets.  |
# BasicBulletKit
Kit for bullets.  Most advanced kit.  Should be able to do most things. 
## Properties
| Type | Property | Description |
|-|-|-|
| Texture | texture | The spritesheet the kit should use. |
## Functionality
- Move in a direction
- Custom speed
- Custom acceleration
	- Custom max speed for acceleration
- Angular velocity to change direction
- Angular acceleration to smoothly change angle
	- Custom max angular velocity for angular acceleration
- Spin for rotating just the sprite
- Optionally fade in and fade out
- Automatically delete bullet when out of a user defined range
- Automatically delete bullets when it meets it's lifetime
- Queue up automatic "patterns" that apply property changes after a condition is met
- Data slots available for custom damage type and value
# BasicItemKit
Kit for items.  Simplified kit with item specific functionality.
## Properties
| Type | Property | Description |
|-|-|-|
| Vector2 | gravity | The gravity vector for bullet falling. |
| float | damp | Decrease in launch speed per frame. |
| float | magnet_strength | Speed at which the item gravitates towards it's target. |
## Functionality
- Move in a direction
- Custom launch dampening
- Custom launch time
- Custom falling gravity
- Spin for rotating just the sprite
- Magnet target for the item to gravitate towards
- Automatically delete item when out of a user defined range
- Automatically delete item when it meets it's lifetime
- Data slots available for custom item type and value
# BasicParticleKit
Kit for particles.  Has very simple behaviour.
## Properties

| Type | Property | Description |
|-|-|-|
| Texture | texture | The spritesheet the kit should use. |
## Functionality
- Move in a direction
- Custom falling gravity
- Automatically delete particle when it meets it's lifetime
- Custom angle
- Optionally force sprite to render upright
- Data slots available for custom item type and value
