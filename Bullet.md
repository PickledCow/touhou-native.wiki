Bullet object.
## Properties
| Type | Property | Description |
|-|-|-|
| Vector2 | position | Position of the bullet on screen. |
| float | angle | Direction the bullet is moving in, measured in radians. |
| float | speed | Speed the bullet travels at, measured in pixels per frame. |
| float | accel | Rate at which the bullet accelerates at, measured in pixels per frame, per frame. |
| float | max_speed | Maximum speed the bullet should accelerate to, measured in pixels per frame. |
| float | wvel | Rate at which the bullet should curve, measured in radians per frame. |
| float | max_wvel | Maximum rate at which the bullet should curve, measured in radians per frame. |
| float | waccel | Rate at which the bullet rotation accelerates at, measured in radians per frame per frame. |
| float | rotation | The sprite rotation offset compared to angle of travel, measured in radians. |
| float | spin | Rate at which the bullet sprite should spin at, measured in radians per frame. |
| float | lifespan | How many frames the bullet should last for before getting deleted.  By default infinity. |
| float | lifetime | How many frames the bullet has existed for. |
| float | scale | Size at which the bullet is rendered at, measured in pixels. |
| float | max_scale | Maximum size at which the bullet sprite should grow to, measured in pixels. |
| float | scale_vel | Rate at which the bullet sprite grows at, measured in pixels per frame. |
| float | hitbox_scale | Hitbox ratio compared to sprite. |
| float | texture_offset | How many pixels the sprite is offset from the hitbox, compared to the spritesheet. |
| float | fade_timer | How many frames left of fade animation the bullet has left to complete. |
| float | fade_time | How many frames of fade animation the bullet has in total.  This variable and the one above can be both modified to have custom fade in time for bullets. |
| bool| fade_delete | Should the bullet fade out when it "dies"? |
| int | layer | The layer at which the bullet renders at.  Higher values render above lower values.  Range of 0 to 255. |
| |  |  |
| Transform2D | transform | Ignore unless you're absolutely sure you know what you're doing.  Used internally as the bullet's transform in the world.  Changing this will **not** update ``position`` or ``rotation``. |
| Vector2 | direction | Ignore unless you're absolutely sure you know what you're doing.  Used internally as the direction vector.  Changing this will **not** update ``angle``. |
| RID | item_rid | Ignore unless you're absolutely sure you know what you're doing.  Used internally to communicate with the Servers. |
| int | shape_index | Ignore unless you're absolutely sure you know what you're doing.  Used internally for collision. |
| int | cycle | Ignore unless you're absolutely sure you know what you're doing.  Used internally to distinguish bullet reuse. |
| Color | bullet_data | Ignore unless you're absolutely sure you know what you're doing.  Used internally to send bullet data to the shaders. |
| Array | patterns | Ignore unless you're absolutely sure you know what you're doing.  Used internally to keep track of upcoming bullet transformations. |
| bool | fading | Ignore unless you're absolutely sure you know what you're doing.  Used internally to keep track of bullet fading. |