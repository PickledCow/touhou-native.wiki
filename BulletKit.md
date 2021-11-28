``BulletKit``s hold data that the bullets work with.
# BasicBulletKit
Kit for bullets, should be able to do most things.
## Properties
| Type | Property | Description |
|-|-|-|
| Texture | texture | The spritesheet the kit should use |
| Material | material | The shader script for picking out the required bullet from the spritesheet. |
| float | texture_width | The width of the spritesheet.  This has to be set manually and should be the width of the spritesheet you provided. |
| float | fade_time | How many frames the bullet should take to fully fade in when spawned. |
| bool | collisions_enabled | Whether or not the bullets should interact with the player.  Should be on for bullets but for particles like graze should be off. |
| int | collision_layer | What layers the bullets should be on.  With default configuration should be only active on layer 2. |
| int | collision_mask | Ignore.  Use for if bullets need to check collision themselves.  Unused in provided kits and needs C++ modifications to enable. |
| Shape2D | collision_shape | The shape that the bullets in the kit should take.  By default it is a circle.  Configured so a radius of 1 fully extends to the edge of the sprite. |
| Vector2 | origin | The 0,0 point of the bullets.  Should be the same position as the origin for your other objects like player, enemies, etc. |
| Rect2 | active_rect | The bounds for when the bullets should despawn if it leaves, relative to the given origin point. |
| float | time_scale| The speed the bullets in the kit run at.  e.g, setting it to 0.5 will slow time down by half. |
| Dictionary | data | Additional custom data that the bullets automatically inherit.  Note this data is not stored in the individual bullets.  |