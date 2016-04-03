# Levels

New levels can be created using [Tiled Map Editor](http://www.mapeditor.org/).

## Layers

There are three layers in use:

* **actors** (object layer) - for all dynamic objects spawned on the map
* **walls** (tile layer) - for solid tiles that block movement and bullets
* **background** (tile layer) - for background tiles

![layers](http://i.imgur.com/BEUPp4D.png)

**Note that both order and names of layers are important!**

## Objects

Object are defined on the object layer and have a set of properties. Two of them are mandatory:

* Name
* Type

Width and height are currently not used, so just use whatever size fits you and the map scale.

An example of defined object:

![object example](http://i.imgur.com/NhZQfNb.png)

There are types of objects that have custom properties too. To make Tiled show custom properties for each type:

1. **View -> Object Types Editor**
2. **File -> Import Object Types...**
3. Select [objecttypes.xml](https://raw.githubusercontent.com/m110/Yet-Another-Zombie-Shooter/master/scripts/objecttypes.xml) file from repository

### Special blocks

| Type      | Name    | Details                  |
| --------- | ------- | ------------------------ |
| node      | start   | Player's start position  |
| node      | end     | Walking on this ends current level |
| terrain   | fence   | Blocks enemies, but Player can walk through |
| terrain   | dummy   | Node that can be used for any purpose, e.g. spawning entity on it's position |

### Pickups

| Type      | Name    | Details                  |
| --------- | ------- | ------------------------ |
| crate     | Any weapon name | Provides a weapon with one full magazine  |
| ammo      | Any weapon name | Provides one magazine for chosen weapon   |
| adrenaline | adrenaline      | Boosts player stamina regen for a short time |
| medpack    | medpack         | Heals player over time |

### Entity

| Property  | Value                             | Details              |
| --------- | --------------------------------- | -------------------- |
| **type**  | entity                            | Spawns an entity     |
| **name**  | zombie, charger, spitter, boomer  | Entity to be spawned |

### Spawner

| Property  | Value   | Details              |
| --------- | --------| -------------------- |
| **type**  | spawner | Spawns a spawner    |
| **name**  | spawner | Any name |

**Custom properties:**

| Property  | Type    | Details                     |
| --------- | ------  | --------------------------- |
| **entity**   | string  | Entity name to be spawned   |
| **interval** | float   | How often spawn occurs in seconds |
| **max**      | integer | Maximum entities that can be alive at a time |

