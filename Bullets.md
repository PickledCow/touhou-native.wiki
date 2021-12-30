
Interface for managing bullets.

Use the menu on the right to navigate.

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
|11 | float | raw | Bullet Clear Red | Red component of the bullet clear colour. |
|12 | float | raw | Bullet Clear Green | Green component of the bullet clear colour. |
|13 | float | raw | Bullet Clear Blue | Blue component of the bullet clear colour. |
|14 | int | type | Type | What type of damage the bullet should inflict. e.g. fire damage. |
|15 | float | damage | Value | How much damage the bullet should do. |

## ItemData
``ItemData`` is a ``PoolRealArray`` storing data about the properties of the item.  The data should be stored in the order:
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
|9 | int | unitless | Bullet Layer | What layer the bullet is rendered at. |
|10 | int | type | Type | What type of item it should be. |
|11 | float | unitless | Value | The value of the item.  e.g. how many life pieces the item grants. |

# Functions
## Bullet creation
Creates bullets with provided configuration.
| Return Type | Function |
|-|-|
| PoolIntArray([BulletID](#bulletid)) | [create_shot_a1](#poolintarraybulletid-create_shot_a1bullet_kit-position-speed-angle-bullet_data-fade) |
| PoolIntArray([BulletID](#bulletid)) | [create_shot_a2](#poolintarraybulletid-create_shot_a2bullet_kit-position-speed-angle-accel-max_speed-bullet_data-fade) |
| PoolIntArray([BulletID](#bulletid)) | [create_item](#poolintarraybulletid-create_itembullet_kit-item_data-position-speed-angle-spin) | 
| void | [create_particle](#p) | 
| Array[PoolIntArray([BulletID](#bulletid))] | [create_pattern_a1](#e) |
| Array[PoolIntArray([BulletID](#bulletid))] | [create_pattern_a2](#e) |

## Bullet modification
Modifies the bullet(s), allows for additional settings not present in Bullet creation functions
| Return Type | Function |
|-|-|
| void | [set_property](#void-set_propertybullet-property-value) |
| void | [set_bullet_property](#void-set_bullet_propertybullet-property-value) |
| void | [set_properties](#void-set_propertiesbullet-properties) |
| void | [set_bullet_properties](#void-set_bullet_propertiesbullet-properties) |
| void | [set_properties_bulk](#void-set_properties_bulkbullets-properties) |
| void | [set_bullet_properties_bulk](#void-set_bullet_properties_bulkbullets-properties) |
| void | [set_magnet_target](#void-set_magnet_targetitem-target) |
| void | [delete](#void-deletebullet) |

## Bullet transformations
Queues up a bullet transformation that can be set on bullet creation and left alone, removing the need to keep track of the bullet.
| Return Type | Function |
|-|-|
| void | [add_pattern](#void-add_patternbullet-trigger_type-counter-properties) |
| void | [add_transform](#void-add_transformbullet-trigger_type-counter-properties) |
| void | [add_translate](#void-add_translatebullet-trigger_type-counter-properties) |
| void | [add_multiply](#void-add_multiplybullet-trigger_type-counter-properties) |
| void | [add_aim_at_point](#void-add_aim_at_pointbullet-trigger_type-counter-point) |
| void | [add_aim_at_object](#void-add_aim_at_objectbullet-trigger_type-counter-object) |
| void | [add_go_to_object](#void-add_go_to_objectbullet-trigger_type-counter-object) |
| void | [add_change_bullet](#void-add_change_bulletbullet-trigger_type-counter-bullet_data-fade_in) |
| void | [add_pattern_bulk](#void-add_pattern_bulkbullets-trigger_type-counter-properties) |
| void | [add_transform_bulk](#void-add_transform_bulkbullets-trigger_type-counter-properties) |
| void | [add_translate_bulk](#void-add_translate_bulkbullets-trigger_type-counter-properties) |
| void | [add_multiply_bulk](#void-add_multiply_bulkbullets-trigger_type-counter-properties) |
| void | [add_aim_at_point_bulk](#void-add_aim_at_point_bulkbullets-trigger_type-counter-point) |
| void | [add_aim_at_object_bulk](#void-add_aim_at_object_bulkbullets-trigger_type-counter-object) |
| void | [add_go_to_object_bulk](#void-add_go_to_object_bulkbullets-trigger_type-counter-object) |
| void | [add_change_bullet_bulk](#void-add_change_bullet_bulkbullets-trigger_type-counter-bullet_data-fade_in) |


## Bullet query
Gets bullet data to do logic with.
| Return Type | Function |
|-|-|
| Variant | [get_property](#variant-get_propertybullet-property) |
| Variant | [get_bullet_property](#variant-get_bullet_propertybullet-property) |
| bool | [is_deleted](#bool-is_deletedbullet) 
| bool | [is_bullet_valid](#bool-is_bullet_validbullet) |

## System query
Gets data about the system.
| Return Type | Function |
|-|-|
| int | [get_total_active_bullets](#int-get_total_active_bullets) |
| int | [get_total_available_bullets](#int-get_total_available_bullets) |
| int | [get_active_bullets](#int-get_active_bulletskit) |
| int | [get_available_bullets](#int-get_available_bulletskit) |
| int | [get_pool_size](#int-get_pool_sizekit) |
| int | [get_z_index](#int-get_z_indexkit) |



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
Creates a bullet with the given configurations, and returns a bullet id.  Has some extra parameters compared to ``create_shot_a1``.


### PoolIntArray([BulletID](#bulletid)) create_item(bullet_kit, item_data, position, speed, angle, spin)
#### Arguments
| # | Name       | Type                                                                              | Description                                           |
| - | ---------- | --------------------------------------------------------------------------------- | ----------------------------------------------------- |
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit the item should be created from               |
| 2 | item_data  | PoolRealArray([ItemData](#bulletdata))                                            | Item data to build the item from                      |
| 3 | position   | Vector2                                                                           | Item starting position.                                 |
| 4 | speed      | float                                                                             | Item launch speed in pixels per frame.                |
| 5 | angle      | float                                                                             | Item launch angle in radians.                         |
| 6 | spin       | float                                                                             | Rate of item spin while the item is launching. |
#### Returns
``PoolIntArray(BulletID)`` Bullet ID to use with other functions.
#### Description
Creates an item with the given configurations, and returns a bullet id.

If ``speed`` is 0, the item won't perform it's launching animation.
### void create_particle(bullet_kit, position, size, color, drift, upright)
#### Arguments
| # | Name       | Type                                                                              | Description                                           |
| - | ---------- | --------------------------------------------------------------------------------- | ----------------------------------------------------- |
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit the item should be created from               |
| 2 | position   | Vector2                                                                           | Particle starting position.                                 |
| 3 | size | float | The size to render the particle at. |
| 4 | color | Color | The color data of the particle to be used for the shader. |
| 5 | drift | Vector2 | Drift vector to move the particle at per frame. |
| 6 | upright | bool | Whether the particle sprite should be locked upright. |
#### Description
Creates a particle with the provided configuration.  

### Array[PoolIntArray([BulletID](#bulletid))] create_pattern_a1(bullet_kit, mode, position, r1, speed1, angle, density, spread, bullet_data, fade)
#### Arguments
| # | Name        | Type                                                                              | Description |
| - | ----------- | --------------------------------------------------------------------------------- |-|
| 1 | bullet_kit  | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit the bullet should be created from |
| 2 | mode        | int                                                                               | Type of pattern to shoot, see modes below. |
| 3 | position    | Vector2                                                                           | Pattern origin position. |
| 4 | r1       | float                                                                             | How far away from the origin the bullets spawn at.
| 5 | speed1       | float                                                                             | Speed of bullets in pixels per frame. |
| 6 | angle       | float                                                                             | Aim of the pattern to the player in radians.
| 7 | density   | int                                                                             | How dense the pattern is in bullet count. |
| 8 | spread   | float                                                                             | How spread out the pattern is. |
| 9 | bullet_data | PoolRealArray([BulletData](#bulletdata))                                        | Bullet data to build the bullet from. |
| 10 | fade        | bool                                                                              | Whether or not the bullet should fade into existence. |
#### Modes
Values outside of these will result in no bullets being fired.
##### PATTERN.RING
Shoots in a perfect ring formation.

``spread`` variable does not do anything.

##### PATTERN.ARC
Shoots in an arc formation.

``spread`` measures the angle of the arc from start to end in radians; bullets will be present on the edges of the angles.

If ``density`` is even, the bullets will shoot around the player.

##### PATTERN.POLYGON
Shoots in a polygonal formation

``spread`` measures how many sides the polygon should have.

``density`` measures how many bullets should be present per side of the shape.
#### Returns

``Array[PoolIntArray([BulletID](#bulletid))]`` Array of Bullet IDs for use with other functions.

#### Description
Creates multiple bullets in a certain formation and returns an array of bullet ids.

### Array[PoolIntArray([BulletID](#bulletid))] create_pattern_a2(bullet_kit, mode, position, r1, r2, speed1, speed2, angle, density, stack, spread,  bullet_data, fade)
#### Arguments
| # | Name        | Type                                                                              | Description |
| - | ----------- | --------------------------------------------------------------------------------- |-|
| 1 | bullet_kit  | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit the bullet should be created from |
| 2 | mode        | int                                                                               | Type of pattern to shoot, see modes below. |
| 3 | position    | Vector2                                                                           | Pattern origin position. |
| 4 | r1       | float                                                                             | Upper limit of how far the bullets shoot at. Guaranteed to always include this value. |
| 5 | r2       | float                                                                             | Lower limit to how far the bullets shoot at.
| 6 | speed1       | float                                                                             | Upper limit of the speed of the bullets in pixels per frame. Guaranteed to always include this value. |
| 7 | speed2       | float                                                                             | Lower limit of the speed of the bullets in pixels per frame. |
| 8 | angle       | float                                                                             | Aim of the pattern to the player in radians.
| 9 | density   | int                                                                             | How dense the pattern is in bullet count. |
| 10 | stack   | int                                                                             | How many bullets deep does the pattern extend to. |
| 11 | spread   | float                                                                             | How spread out the pattern is. |
| 12 | bullet_data | PoolRealArray([BulletData](#bulletdata))                                        | Bullet data to build the bullet from. |
| 13 | fade        | bool                                                                              | Whether or not the bullet should fade into existence. |
#### Modes
Values outside of these will result in no bullets being fired.
##### PATTERN_ADV.RINGS
Shoots in perfect ring formations.

``spread`` variable does not do anything.

Shoots ``stack`` amount of rings, with the rings' radius and speed scaling from ``r2``/``speed2`` to ``r1``/``speed1``. ``r1``/``speed1`` are guaranteed to be present (relevant if either values are set to 1).

##### PATTERN_ADV.FAN
Shoots in an arc formation.

``spread`` measures the angle of the arc from start to end in radians; bullets will be present on the edges of the angles.

If ``density`` is even, the bullets will shoot around the player.

Shoots ``stack`` amount of rings, with the rings' radius and speed scaling from ``r2``/``speed2`` to ``r1``/``speed1``. ``r1``/``speed1`` are guaranteed to be present (relevant if either values are set to 1).

##### PATTERN_ADV.POLYGON
Shoots in a polygonal formation

``spread`` measures how many sides the polygon should have.

``density`` measures how many bullets should be present per side of the shape.

Shoots ``stack`` amount of rings, with the rings' radius and speed scaling from ``r2``/``speed2`` to ``r1``/``speed1``. ``r1``/``speed1`` are guaranteed to be present (relevant if either values are set to 1).

#### Returns

``Array[PoolIntArray([BulletID](#bulletid))]`` Array of Bullet IDs for use with other functions.

#### Description
Creates multiple bullets in a certain formation and returns an array of bullet ids.  Capable of more advanced patterns than ``create_pattern_a1``.

## Bullet modifications
###  void set_property(bullet, property, value)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions |
| 2 | property | String | Name of the property. |
| 3 | value | Variant | Value to set. |
#### Description
Changes a bullet's property with the value provided.
###  void set_property(bullet, property, value)
Alias of ``set_property``.

###  void set_properties(bullet, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions |
| 2 | properties | Dictionary | Dictionary of proterties to change. |
#### Description
Changes the bullet's properties with the values provided.
###  void set_bullet_properties(bullet, properties)
Alias of ``set_properties``.

###  void set_properties_bulk(bullets, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | ID of bullet from Bullet creation functions |
| 2 | properties | Dictionary | Dictionary of proterties to change. |
#### Description
Changes the bullet's properties with the values provided.
###  void set_bullet_properties_bulk(bullets, properties)
Alias of ``set_properties_bulk``.

###  void set_magnet_target(item, target)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | item| PoolIntArray([BulletID](#bulletid)) | ID of item from ''create_item''. |
| 2 | target | Node2D | Target to magnet to. |
#### Description
Sets the target to magnet to for a provided item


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


### void add_multiply(bullet, trigger_type, counter, properties)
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
Multiplies the bullet properties of the bullet with the given values after a criteria is met.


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

### void add_pattern_bulk(bullets, trigger_type, counter, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | Array of ID of bullet from Bullet creation functions |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type |
| 4 | properties | Dictionary | Dictionary of properties that should change |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Sets bullet properties after a criteria is met.

### void add_transform_bulk(bullets, trigger_type, counter, properties)
Alias of [add_pattern](#void-add_patternbullet-trigger_type-counter-properties) for naming consistency.

### void add_translate_bulk(bullets, trigger_type, counter, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | PoolIntArray([BulletID](#bulletid)) | Array of ID of bullet from Bullet creation functions |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type |
| 4 | properties | Dictionary | Dictionary of properties that should change |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Adds to the bullet properties of the bullet after a criteria is met.


### void add_multiply_bulk(bullets, trigger_type, counter, properties)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | Array of ID of bullet from Bullet creation functions |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type |
| 4 | properties | Dictionary | Dictionary of properties that should change |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Multiplies the bullet properties of the bullet with the given values after a criteria is met.


### void add_aim_at_point_bulk(bullets, trigger_type, counter, point)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | Array of ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | point | Vector2 | Point at which the bullet should aim at. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Aims the bullet at the specified point after a criteria is met.

### void add_aim_at_object_bulk(bullets, trigger_type, counter, object)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | Array of ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | object | Node2D | Object the bullet should aim at. This does not include bullets. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Aims the bullet at the specified object after a criteria is met.


### void add_go_to_object_bulk(bullets, trigger_type, counter, object)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | Array of ID of bullet from Bullet creation functions. |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets. |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type. |
| 4 | object | Node2D | Object the bullet should go to. This does not include bullets. |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Moves the bullet to the specified object after a criteria is met.

### void add_change_bullet_bulk(bullets, trigger_type, counter, bullet_data, fade_in)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullets | Array[PoolIntArray([BulletID](#bulletid))] | Array of ID of bullet from Bullet creation functions. |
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

### Variant get_bullet_property(bullet, property)
Alias of ``get_property``.

### bool is_deleted(bullet)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
#### Returns
``true`` if the bullet is still active on-screen, ``false`` otherwise.

### bool is_bullet_valid(bullet)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet | PoolIntArray([BulletID](#bulletid)) | ID of bullet from Bullet creation functions. |
#### Returns
Inverse of ``is_deleted``.
``false`` if the bullet is still active on-screen, ``true`` otherwise.

## System query
### int get_total_active_bullets()
#### Returns
Count of bullets currently active.

### int get_total_available_bullets()
#### Returns
Count of bullets currently inactive.

### int get_active_bullets(kit)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit to query. |
#### Returns
Count of bullets currently active in the selected kit.

### int get_available_bullets(kit)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit to query. |
#### Returns
Count of bullets currently inactive in the selected kit.

### int get_pool_size(kit)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit to query. |
#### Returns
Count of the maximum bullet count of the kit.

### int get_z_index(kit)
#### Arguments
| # | Name | Type | Description |
|-|-|-|-|
| 1 | bullet_kit | Resource([BulletKit](https://github.com/PickledCow/touhou-native/wiki/BulletKit)) | The kit to query. |
#### Returns
The z-index of the bullet kits.

			
