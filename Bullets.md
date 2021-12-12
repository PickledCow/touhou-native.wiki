Interface for managing bullets.
# Types
## BulletID
``BulletID`` is a ``PoolIntArray`` storing data about the bullet's location in the system.  It is not important to know how this works. 
## BulletData
``BulletData`` is a ``PoolRealArray`` storing data about the properties of the bullet.  The data should be stored in the order:
| # | Type | Units | Data Function | Notes |
|-|-|-|-|-|
| 1 | int | pixels | Texture source rect x | Value **must** be an integer. |
| 2 | int | pixels | Texture source rect y | Value **must** be an integer. |
| 3 | int | pixels | Texture source width | Value **must** be an integer. |
| 4 | int | pixels | Texture source height | Value **must** be an integer. |
| 4 | float | pixels | Bullet size | At what size the bullets get rendered.  For normal bullets, it is always rendered square so sourcing a non-square area will squish the sprite. |
| 6 | float | ratio | Hitbox ratio | What ratio of the sprite's width should be hitbox.  Value should range from 0 to 1, no reason for it to go outside of that range. 
| 7 | int | pixels | Sprite offset y | Offsets the bullet sprite vertically in proportion to the spritesheet.  Value **must** be an integer. |
| 8 | int | sprite count | Animation frames | How many frames of animation the bullet has.  0 and 1 do the same thing.  Value **must** be an integer. |
| 9 | float | radians/frame | Spin | What speed the bullet sprite spins at.  0 for no spin. |
|10 | int | unitless | Bullet Layer | What layer the bullet is rendered at. |

# Functions
## Bullet creation
It does the creating bullet.
| Return Type | Function |
|-|-|
| PoolIntArray([BulletID](#bulletid)) | [create_shot_a1](#poolintarraybulletid-create_shot_a1bullet_kit-position-speed-angle-bullet_data-fade) |
| PoolIntArray([BulletID](#bulletid)) | [create_shot_a2](#poolintarraybulletid-create_shot_a2bullet_kit-position-speed-angle-accel-max_speed-bullet_data-fade) |
## Bullet modification
Modifies the bullet, allows for additional settings not present in Bullet creation functions
| Return Type | Function |
|-|-|
| void | [set_property](#void-set_propertybullet-property-value) |
| void | [delete](#void-deletebullet) |

## Bullet transformations
Queues up a bullet transformation that can be set on bullet creation and left alone, removing the need to keep track of the bullet.
| Return Type | Function |
|-|-|
| void | [add_pattern](#void-add_patternbullet-trigger_type-counter-properties) |
| void | [add_transform](#void-add_transformbullet-trigger_type-counter-properties) |
| void | [add_translate](#void-add_translatebullet-trigger_type-counter-properties) |
| void | [add_aim_at_point](#void-add_aim_at_pointbullet-trigger_type-counter-point) |
| void | [add_aim_at_object](#void-add_aim_at_objectbullet-trigger_type-counter-object) |
| void | [add_go_to_object](#void-add_go_to_objectbullet-trigger_type-counter-object) |
| void | [add_change_bullet](#void-add_change_bulletbullet-trigger_type-counter-bullet_data-fade_in) |


## Bullet query
Gets bullet data to do logic with.
| Return Type | Function |
|-|-|
| Variant | [get_property](#variant-get_propertybullet-property) |
| bool | [is_deleted](#bool-is_deletedbullet) |

## System query
Gets data about the system.
| Return Type | Function |
|-|-|
| int | [get_total_active_bullets](#int-get_total_active_bullets) |



# Function descriptions
## Bullet creation
### PoolIntArray([BulletID](#bulletid)) create_shot_a1(bullet_kit, position, speed, angle, bullet_data, fade)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit the bullet should be created from |
| 2 | position | Vector2 | Bullet starting position. |
| 3 | speed | float | Bullet speed in pixels per frame. |
| 4 | angle | float | Bullet angle in radians. |
| 5 | bullet_data | PoolRealArray([BulletData](#bulletdata)) | Bullet data to build the bullet from. |
| 6 | fade | bool | Whether or not the bullet should fade into existence. |
#### Returns
``PoolIntArray(BulletID)`` Bullet ID to use with other functions.
#### Description
Creates a bullet with the given configurations, and returns a bullet id.


### PoolIntArray([BulletID](#bulletid)) create_shot_a2(bullet_kit, position, speed, angle, accel, max_speed, bullet_data, fade)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit the bullet should be created from |
| 2 | position | Vector2 | Bullet starting position. |
| 3 | speed | float | Bullet speed in pixels per frame. |
| 4 | angle | float | Bullet angle in radians. |
| 5 | accel | float | Bullet acceleration in pixels per frame, per frame. |
| 6 | max_speed| float | Bullet maximum speed in pixels per frame. |
| 7 | bullet_data | PoolRealArray([BulletData](#bulletdata))| Bullet data to build the bullet from. |
| 8 | fade | bool | Whether or not the bullet should fade into existence. |
#### Returns
``PoolIntArray(BulletID)`` Bullet ID to use with other functions.
#### Description
Creates a bullet with the given configurations, and returns a bullet id.  Has some extra parameters compared to ``create_shot_a1``

## Bullet modification
### void set_property(bullet, property, value)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions |
| 2 | property | String | Name of the property. |
| 3 | value | Variant | Value to set. |
#### Description
Changes a bullet's property with the value provided.

### void delete(bullet)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions |
#### Description
Deletes the bullet instantly.


## Bullet transformations
### void add_pattern(bullet, trigger_type, counter, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type |
| 4 | properties | Dictionary | Dictionary of properties that should change |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Sets bullet properties after a criteria is met.

### void add_transform(bullet, trigger_type, counter, properties)
Alias of [add_pattern](#void-add_patternbullet-trigger_type-counter-properties) for naming consistency.

### void add_translate(bullet, trigger_type, counter, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type |
| 4 | properties | Dictionary | Dictionary of properties that should change |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Adds to the bullet properties of the bullet after a criteria is met.


### void add_aim_at_point(bullet, trigger_type, counter, point)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | point | Vector2 | Point at which the bullet should aim at. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Aims the bullet at the specified point after a criteria is met.

### void add_aim_at_object(bullet, trigger_type, counter, object)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | object | Node2D | Object the bullet should aim at. This does not include bullets. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Aims the bullet at the specified object after a criteria is met.


### void add_go_to_object(bullet, trigger_type, counter, object)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | object | Node2D | Object the bullet should go to. This does not include bullets. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Moves the bullet to the specified object after a criteria is met.

### void add_change_bullet(bullet, trigger_type, counter, bullet_data, fade_in)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | bullet_data | PoolRealArray([BulletData](#bulletdata)) | Bullet data to update the bullet to. |
| 5 | fade_in | bool | Whether or not to fade into the new bullet. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Changes the bullet type after a criteria is met.

## Bullet query
### Variant get_property(bullet, property)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
| 2 | property | String | Property to get. |
#### Returns
Value of requested property.

### bool is_deleted(bullet)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
#### Returns
``true`` if the bullet is still active on-screen, ``false`` otherwise.

## System query
### int get_total_active_bullets()
#### Returns
Count of bullets currently active.

			
