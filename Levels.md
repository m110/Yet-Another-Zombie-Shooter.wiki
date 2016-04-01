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

### Special blocks

| Name      | Type    | Details                  |
| --------- | ------- | ------------------------ |
| start     | node    | Player's start position  |
| end       | node    | Walking on this ends current level |
| fence     | terrain | Blocks enemies, but Player can walk through |

### Entity

| Property  | Value                                     | Details              |
| --------- | --------------------------------- | -------------------- |
| type      | entity                            | Spawns an entity     |
| name      | zombie, charger, spitter, boomer  | Entity to be spawned |

### Spawner

| Property  | Value                                     | Details              |
| --------- | --------| -------------------- |
| type      | spawner | Spawns an spawner    |
| name      | spawner | Any name |

Custom properties:

| Property  | Type    | Details                     |
| --------- | ------  | --------------------------- |
| entity    | string  | Entity name to be spawned   |
| interval  | float   | How often spawn occurs in seconds |
| max       | integer | Maximum entities that can be alive at a time |

