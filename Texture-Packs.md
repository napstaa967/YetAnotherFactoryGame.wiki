# Introduction
Texture packs can be made for the game, and you can apply them without replacing the pck file  
a template is added on every update

Ever since version -0.6, support for texture packs was added

ever since -0.4, a default texture zip was shipped with each release for people to change aspects

# Using Texture Packs
## Installing
Pre -0.4:
1. open your YAFG folder (godot data one)
2. make a new folder called "TexturePacks"
3. drop the textures folder inside it

Post -0.4:
1. copy the texture pack's folder into the YAFG folder
2. load the folder from the game (load the folder where the textures folder is inside of, not the textures folder)

### List of texture packs
* [Ettuce (for 2022.03.14)](https://github.com/napstaa967/YetAnotherFactoryGame/files/8250514/Ettuce.zip) ([Ettucing](https://twitter.com/ettucin))

# Making Texture Packs
making texture packs is simple, since all you need to do is modify textures

## Texture Overrides
**This feature is not avaiable yet!**

this is still under development, plan is to release in v 0.1.0

Texture Overrides allow you to change the behavior of how textures behave (ex, rotate icons instead of using different textures)

overrides are loaded in order

### Adding Overrides

#### Defaults

these overrides are the set default values, if a value isn't added in the overrides, it'll use these

| Override                  | Description                                                                                                  | Type   | Default                     |
|---------------------------|--------------------------------------------------------------------------------------------------------------|--------|-----------------------------|
| default_texture           | Sets the path for the default texture                                                                        | String | "textures/misc/missing.png" |
| default_texture_rotation  | Sets the default rotation in degrees for the override                                                        | Number | 0                           |
| default_texture_direction | Sets the default direction for the used base texture, if set, the texture will auto rotate, ignores rotation | String | "none"                      |

#### Overrides

custom overrides can be added for custom conveyors

##### Normal Overrides

overrides used for a normal instance
use "overrides: {}"

| Name       | Description                                            |
|------------|--------------------------------------------------------|
| all        | Overrides properties without conditions                |
| leftright  | Overrides properties if the direction is left or right |
| updown     | Overrides properties if the direction is up or down    |
| left       | Overrides properties if the direction is left          |
| right      | Overrides properties if the direction is right         |
| up         | Overrides properties if the direction is up            |
| down       | Overrides properties if the direction is down          |

##### Icon Overrides

overrides used for an icon
use "icon_overrides: {}"

| Setting         | Description                                            |
|-----------------|--------------------------------------------------------|
| use_normal_tex  | Sets if the normal texture should be used instead      |

| Name            | Description                                            |
|-----------------|--------------------------------------------------------|
| all             | Overrides properties without conditions                |
| leftright       | Overrides properties if the direction is left or right |
| updown          | Overrides properties if the direction is up or down    |
| left            | Overrides properties if the direction is left          |
| right           | Overrides properties if the direction is right         |
| up              | Overrides properties if the direction is up            |
| down            | Overrides properties if the direction is down          |

##### Arrow Overrides

overrides used for an arrow in progress bars
use "icon_overrides: {}"

| Setting         | Description                                            |
|-----------------|--------------------------------------------------------|
| use_def_as_base | Sets the empty texture as the default texture          |

| Name            | Description                                            |
|-----------------|--------------------------------------------------------|
| all             | Overrides properties without conditions                |
| leftright       | Overrides properties if the direction is left or right |
| updown          | Overrides properties if the direction is up or down    |
| left            | Overrides properties if the direction is left          |
| right           | Overrides properties if the direction is right         |
| up              | Overrides properties if the direction is up            |
| down            | Overrides properties if the direction is down          |

#### Override Options

these are specific overrides that will replace the defalt values

##### Normal Overrides

these are override options that can be used in normal overrides

| Override        | Description                                                                                   | Type    | Default           |
|-----------------|-----------------------------------------------------------------------------------------------|---------|-------------------|
| enable          | Turns on or off the override, False if override isn't added, true if added                    | Boolean | True              |
| rotation        | Sets the default rotation in degrees for the override, ifset, the default will be overwritten | Number  | Default Set Value |
| flipx           | Sets if the X axis of the texture should be flipped                                           | Boolean | False             |
| flipy           | Sets if the Y axis of the texture should be flipped                                           | Boolean | False             |
| path            | Sets the path for the specific texture                                                        | String  | Default Set Value |
| use_default_rot | Sets the instance's rotation to be the same as the overrides                                  | Boolean | False             |
| auto_rotate     | Sets the instance to rotate automatically                                                     | Boolean | False             |

##### Icon Overrides

these are override options that can be used in icon overrides

| Override         | Description                                                                                   | Type    | Default           |
|------------------|-----------------------------------------------------------------------------------------------|---------|-------------------|
| enable           | Turns on or off the override, False if override isn't added, true if added                    | Boolean | True              |
| rotation         | Sets the default rotation in degrees for the override, ifset, the default will be overwritten | Number  | Default Set Value |
| flipx            | Sets if the X axis of the texture should be flipped                                           | Boolean | False             |
| flipy            | Sets if the Y axis of the texture should be flipped                                           | Boolean | False             |
| path             | Sets the path for the specific texture                                                        | String  | Default Set Value |
| use_default_icon | Sets the icon to use the overrides texture                                                    | Boolean | False             |

##### Arrow Overrides

these are override options that can be used in arrow overrides for progress bars

| Override               | Description                                                                                   | Type    | Default           |
|------------------------|-----------------------------------------------------------------------------------------------|---------|-------------------|
| enable                 | Turns on or off the override, False if override isn't added, true if added                    | Boolean | True              |
| rotation               | Sets the default rotation in degrees for the override, ifset, the default will be overwritten | Number  | Default Set Value |
| flipx                  | Sets if the X axis of the texture should be flipped                                           | Boolean | False             |
| flipy                  | Sets if the Y axis of the texture should be flipped                                           | Boolean | False             |
| texture_progress_empty | Sets the path for the texture used for empty progress                                         | String  | Default Set Value |
| texture_progress_full  | Sets the path for the texture used for full progress                                          | String  | Default Set Value |
| use_default_icon       | Sets the arrow to use the overrides texture                                                   | Boolean | False             |
| use_default_rot        | Sets the arrow's rotation to be the same as the overrides                                     | Boolean | False             |
| auto_rotate            | Sets the arrow to rotate automatically                                                        | Boolean | False             |
