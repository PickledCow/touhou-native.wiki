# Functions
todo

# Function descriptions
## create_shot_a1(bullet_kit, position, speed, angle, bullet_data, fade)
### Arguments
| # | Name | Type | description |
|-|-|-|-|
| 1 | bullet_kit | Resource(BulletKit) | The kit the bullet should be created from |
| 2 | position | Vector2 | Bullet starting position |
| 3 | speed | float | Bullet speed in pixels per frame |
| 4 | angle | float | Bullet angle in radians |
| 5 | bullet_data | PoolRealArray | Bullet data to build the bullet from |
| 6 | fade | bool | Whether or not the bullet should fade into existence |
### Returns
Bullet id to use with other functions
### Description
Creates a bullet with the given configurations, and returns a bullet id
