# Game

Defined in config/game.ini

| Parameter    | Type    | Possible values | Default | Details           |
| ------------ | ------- | --------------- | ------- | ----------------- |
| campaignAggroRange | float | number >= 0.0 | 350.0 | Distance from which enemies start to attack in campaign mode |
| survivalAggroRange | float | number >= 0.0 | 5000.0 | Distance from which enemies start to attack in survival mode |
| drawDamage | boolean | true or false | true | Whether damage indicators should be visible or not |

# Player

Defined in config/player.ini

| Parameter    | Type    | Possible values | Default | Details           |
| ------------ | ------- | --------------- | ------- | ----------------- |
| baseHealth       | integer | number > 0  | 100     | Base and maximum health |
| baseStamina      | integer | number >= 0 | 100     | Base and maximum stamina | 
| staminaUseTime   | float | number >= 0.0 | 0.01    | How often stamina is drained on sprint |
| staminaRegenTime | float | number >= 0.0 | 0.1     | How fast stamina regenerates |
| baseVelocity     | float | number > 0.0  | 8.0     | Basic movement speed |
| sprintVelocityBonus | float | number >= 0.0 | 4.0  | Bonus speed when sprinting |
| weaponChangeTime    | float | seconds | 0.4  | How long it takes to change a weapon |
| stepTime         | float    | number > 0.0  | 0.35 | How often should step sound play | 
| steps            | float    | number > 0    | 3    | How many steps are played in sound effect |

# Entities

Defined in config/entities.ini

| Parameter    | Type    | Possible values | Default | Details           |
| ------------ | ------- | --------------- | ------- | ----------------- |
| points       | integer | number >= 0     | 0       | How many points player will get for killing this enemy |
| health       | integer | number > 0      | 100     | Base and maximum health |
| damageMin    | integer | number >= 0     | 1       | Minimal damage entity can deal |
| damageMax    | integer | number >= 0     | 1       | Maximal damage entity can deal |
| velocity     | float   | number >= 0.0   | 1.0     | Base movement speed |
| attackInterval | float | number >= 0.0   | 1.0     | Time between attacks |
| ai           | string  | ai name - see below | none | Type of entity's AI |

## AI types

| Name  | Details |
| ----- | ------- |
| none  | Does nothing |
| chase | Chases the victim and attacks in melee range |
| charger | Charges at the victim from distance |
| boomer  | Blows up on contact with the victim |
| spawner | Spawns other entities nearby |
| spitter | Shoots goo at the victim and moves towards |

# Weapons

Defined in config/weapons.ini

## Base

| Parameter    | Type    | Possible values | Default | Details           |
| ------------ | ------- | --------------- | ------- | ----------------- |
| baseVelocity | float   | number >= 0.0   | 10.0    | Base velocity of a bullet |
| burstFactor  | float   | number >= 0.0   | 0.2     | How much multiple bullets spread |

## Each weapon

| Parameter    | Type    | Possible values | Default | Details           |
| ------------ | ------- | --------------- | ------- | ----------------- |
| texture      | integer | number >= 0     | -       | Weapon texture ID |
| slot         | string  | handgun, smg, shotgun, rifle, heavy | -       | Weapon slot |
| mode         | string (multiple) | semi, burst2, burst3, auto | semi | Which modes are available for the weapon |
| magazineType | string  | standard, shotgun | standard | The type of magazine |
| bulletType   | string  | standard, bold, arrow | standard | The type of bullet (texture) |
| bullets      | integer | number > 0      | 1       | How many bullets are fired within single shot |
| capacity     | integer | number > 0      | 10      | How many bullets can one magazine contain |
| cooldown     | float   | seconds         | 0.5     | Time limit between shots |
| reload       | float   | seconds         | 0.5     | How long it takes to reload the weapon (change magazine) |
| recoil       | float   | number >= 0.0   | 2.5     | How much subsequent shots will recoil (0.0 being none) |
| damageMin    | integer | number >= 0     | 1       | Minimal damage this weapon can deal |
| damageMax    | integer | number >= damageMin | 1 | Maximal damage this weapon can deal |
| magazines    | integer | number > 0      | 5       | Maximum magazines the player can hold  for this weapon |
| range        | float   | number >= 0.0   | 0.0 (infinite) | Maximum distance the bullet can travel |
| velocity     | float   | number >= 0.0   | 0.0     | How fast the bullet will travel |
| laserSight   | boolean | true or false   | false   | Is laser sight enabled for the weapon |
| pierceChance | float   | number >= 0.0   | 0.0     | The chance bullet will pierce victim's body (1.0 means 100% |
| pierceDamage | float   | number >= 0.0   | 1.0     | How much the damage will decrease after piercing (1.0 means no change) |

# Pickups

Defined in config/pickups.ini

| Parameter    | Type    | Possible values | Details           |
| ------------ | ------- | --------------- | ----------------- |
| texture      | string  | Name of texture file | Can be a directory if pickups have multiple textures |
| effect       | string  | One of effects  | See below for effects |

## Pickups effects

### heal

Heals player instantly.

* **heal** - heal amount

### healOverTime

Heals player over time.

* **heal** - total heal amount
* **duration** - how long will this effect last on player in seconds
* **ticks** - number of heals over time

### adrenaline

Turns faster stamina regeneration on Player.

* **duration** - how long this effect will last in seconds 

### crate

Adds weapon to player's equipment.

### ammo

Adds magazine for chosen player's weapon.