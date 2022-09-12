This page'll be about understanding how to mod YAFG

this'll introduce you to really basic stuff

## Requirements

- Text Editor which supports GDScript
- Godot Engine (for debugging)
- Latest Version of YAFG
- Decent GDScript Skill

## Preparing

Mods are stored on the game's folder usually located inside `%appdata%\Ettu-Rensert\YetAnotherFactoryGame\mods` on windows

Mods will be loaded on startup and will not be reloaded until the game is restarted

Do not install shady mods, as i am **NOT** adding an antivirus to the game.

All mods have a `manifest.json` file so that they can be loaded in on the game, if this file is missing the mod will be ignored by the loader

### Manifest Formatting

Manifests can be configured differently for the mod in question

this is an example manifest for a mod

```json
{
    "version_min": "0.1_7",
    "version": "0.0",
    "name": "Mod Name",
    "description": "long description",
    "namespace": "mod_namespace",
    "icon": "path_to_icon.png"
}
```

manifests have special variables that you can add for added behavior

| **Variable** | **Behavior**                                         |
| ------------ | ---------------------------------------------------- |
| init         | runs code once the game is opened                    |
| game         | runs code once a savefile has been loaded or created |
| save         | runs code once a savefile has been saved             |

all of these are optional, but can be useful to have

icons will be resized to fit

all mods with a `version_min` higher than the game's version will refuse to load

## Tile JSONs

Tile JSONs are JSON files used for loading new tiles into the game

these jsons can include extra variables for data

this is an example of one

```json
{
    "type": "builtins:tile",
    "id": "builtins:custom_tile",
    "script": "./placement.gd",
    "rscript": "./runtime.gd",
    "categories": ["builtins:basics"]
}
```

these types of jsons also have special variables

the following table contains information about them

| **Variable** | **Type** | **Default**      | **Behavior**                                                                                                                  |
| ------------ | -------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| script       | string   | null             | contains the script to be run when placing the tile                                                                           |
| rscript      | string   | null             | contains the script to be used after placement                                                                                |
| categories   | array    | ["builtins:all"] | contains the tile categories for the placement menu, adding "builtins:hidden" will hide this tile from the "builtins:all" tab |
| path         | array    | null             | all the variable names inside the array will be treated as paths and will be formatted as so                                  |

## Tile Class

The "Tile" class is used for creating mod tiles including Items, Floors, Roofs and Machines

the following example is how you should initialize an Item inside a runtime script

```gdscript
# extending the custom tile class
extends Tile

func _init(): 
    # all movables have to have the enum value TILE_MOVABLE
    # all basic tile variables are initialized here instead of set on the json
    # allowing for versatile modification
    type = TILE_MOVABLE
    # this is just a default for placement, ignore it
    placing = false
    sell_cost = 90
    buy_cost = 0
    namespace = "namespace"
    identifier = "identifier"
    # these 2 are used for solid tiles which use the electricity mechanic
    electrical_cost = 0
    electrical_timer = 0
    # determines the item hitbox
    tile_size = Vector2(64,64)

func _ready():
    if !placing:
        # for moving the object
        var tween = Tween.new()
        tween.name = "MovementTween"
        add_child(tween)
        # this function will setup the basic tile stuff, make sure to
        # run it after verifying placement is disabled
        _tile_setup(self)
        # this is for updating the sprite
        set_texture_state("default", tile_size/2, 0, 0)
```

| **Variable**      | **Type**          | **Default**                       | **Behavior**                                                                                                    |
| ----------------- | ----------------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| type              | Enum/Int          | TILE_SOLID/0                      | defines the tile type, possible values are TILE_SOLID, TILE_TRANSPARENT, TILE_OVERLAPPING and TILE_MOVABLE      |
| sell_cost         | Int               | 0                                 | defines the amount of cash given back after selling/removing the tile                                           |
| buy_cost          | Int               | 0                                 | defines the amount of cash taken after placing the tile, does not take effect on tiles generated by other tiles |
| namespace         | String            | Mainfest's namespace or "unknown" | defines the tile's namespace                                                                                    |
| identifier        | String            | ""                                | defines the tile's identifier                                                                                   |
| persistent_values | Array             | []                                | defines values that persist on the savefile                                                                     |
| electrical_cost   | Int               | 0                                 | defines the due cash to be added every `electrical_timer` seconds                                               |
| electrical_timer  | Float             | 0                                 | defines the time interval in which `electrica_cost` will be added to the due cash                               |
| tile_size         | Vector2           | (64,64)                           | defines the tile's hitbox                                                                                       |
| _name             | String            | unknown                           | defines the name to be shown in the placement menu                                                              |
| description       | Multi-Line String | unknown                           | defines the description to be shown in the placement menu                                                       |

The Tile class also has included functions that can be used

| **Function**           | **Arguments**                                                                                   | **Returns** | **Behavior**                                                                                                                                             |
| ---------------------- | ----------------------------------------------------------------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| configure              | _data: Dictionary                                                                               | Void        | Initializes the basic values from a dictionary                                                                                                           |
| setup_electrical       | none                                                                                            | Void        | Initializes the electrcitiy loop                                                                                                                         |
| _electrical_add_cost   | amount: Int                                                                                     | Void        | Adds `amount` to the due cash, if amount is null, it'll add `electrical_cost` instead                                                                    |
| _tile_setup            | node: Tile, usesanim: Bool                                                                      | Void        | Creates a base tile with the initialized values, usesanim determines whether the tile should use an animated sprite or not                               |
| setup_animated_texture | state: String, _size: Vector2, flags: Int, interp: Int, _identifier: String, _namespace: String | Void        | Sets up a new animated texture from the specified state, this does not play the animation, and it'll overwrite any previous animation with the same name |
| set_texture_state      | state: String, _size: Vector2, flags: Int, interp: Int, _identifier: String, _namespace: String | Void        | Sets the current tile's sprite, if nonexistant, it will create a new one                                                                                 |
