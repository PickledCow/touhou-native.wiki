Interface for managing bullets.
# Functions
## Bullet creation
It does the creating bullet.
| Return Type | Function |
|-|-|
| PoolIntArray(BulletID) | [create_shot_a1](#poolintarraybulletid-create_shot_a1bullet_kit-position-speed-angle-bullet_data-fade) |
| PoolIntArray(BulletID) | [create_shot_a2](#poolintarraybulletid-create_shot_a2bullet_kit-position-speed-angle-accel-max_speed-bullet_data-fade) |
## Bullet modification
Modifies the bullet, allows for additional settings not present in Bullet creation functions
| Return Type | Function |
|-|-|
| void | [delete](#void-deletebullet) |

## Bullet transformations
Queues up a bullet transformation that can be set on bullet creation and left alone, removing the need to keep track of the bullet.
| Return Type | Function |
|-|-|
| void | [add_pattern](#void-add_patternbullet-trigger_type-counter-properties) |

## Bullet query
Gets bullet data to do logic with.
| Return Type | Function |
|-|-|
| bool | [is_deleted](#bool-is_deletedbullet) |


# Function descriptions
## Bullet creation
### PoolIntArray([BulletID](test)) create_shot_a1(bullet_kit, position, speed, angle, bullet_data, fade)
#### Arguments
| # | Name | Type | description |
|-|-|-|-|
| 1 | bullet_kit | Resource(BulletKit) | The kit the bullet should be created from |
| 2 | position | Vector2 | Bullet starting position |
| 3 | speed | float | Bullet speed in pixels per frame |
| 4 | angle | float | Bullet angle in radians |
| 5 | bullet_data | PoolRealArray | Bullet data to build the bullet from |
| 6 | fade | bool | Whether or not the bullet should fade into existence |
#### Returns
``PoolIntArray(BulletID)`` Bullet ID to use with other functions.
#### Description
Creates a bullet with the given configurations, and returns a bullet id.


### PoolIntArray([BulletID](test)) create_shot_a2(bullet_kit, position, speed, angle, accel, max_speed, bullet_data, fade)
#### Arguments
| # | Name | Type | description |
|-|-|-|-|
| 1 | bullet_kit | Resource(BulletKit) | The kit the bullet should be created from |
| 2 | position | Vector2 | Bullet starting position |
| 3 | speed | float | Bullet speed in pixels per frame |
| 4 | angle | float | Bullet angle in radians |
| 5 | accel | float | Bullet acceleration in pixels per frame, per frame |
| 6 | max_speed| float | Bullet maximum speed in pixels per frame |
| 7 | bullet_data | PoolRealArray | Bullet data to build the bullet from |
| 8 | fade | bool | Whether or not the bullet should fade into existence |
#### Returns
``PoolIntArray(BulletID)`` Bullet ID to use with other functions.
#### Description
Creates a bullet with the given configurations, and returns a bullet id.  Has some extra parameters compared to ``create_shot_a1``

## Bullet modification
### void delete(bullet)
#### Arguments
| # | Name | Type | description |
|-|-|-|-|
| 1 | bullet | PoolIntArray(()) | ID of bullet from Bullet creation functions |
#### Description
Deletes the bullet instantly.


## Bullet transformations
### void add_pattern(bullet, trigger_type, counter, properties)
#### Arguments
| # | Name | Type | description |
|-|-|-|-|
| 1 | bullet | PoolIntArray(BulletID) | ID of bullet from Bullet creation functions |
| 2 | trigger_type | int | What trigger should occur for the given properties should be applied to the bullets |
| 3 | counter | float | Counter for when the trigger should occur, dependent on the value of trigger_type |
| 4 | properties | Dictionary | Dictionary of properties that should change |
#### Modes
The requirements for the properties to be applied is dependent on ``trigger_type``, potential values of them are:
##### Constants.TRIGGER.TIME
Triggers after ``counter`` frames of running this function.
#### Description
Changes properties of the bullet after a certain criteria is met.

## Bullet query
### bool is_deleted(bullet)
#### Arguments
| # | Name | Type | description |
|-|-|-|-|
| 1 | bullet | PoolIntArray(BulletID) | ID of bullet from Bullet creation functions |
#### Returns
``true`` if the bullet is still active on-screen, ``false`` otherwise.

			
