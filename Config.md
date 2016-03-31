# Config

## Weapons

Defined in config/weapons.ini

| Parameter    | Type    | Possible values   | Default | Details           |
| ------------ | ------- | ----------------- | ------- | ----------------- |
| texture      | integer | any number >= 0   | -       | Weapon texture ID |
| slot         | string  | handgun, smg, shotgun, rifle, heavy | -       | Weapon slot |
| mode         | string (multiple) | semi, burst2, burst3, auto | semi | Which modes are available for the weapon |
| magazineType | string  | standard, shotgun | standard | The type of magazine |
| bulletType   | string  | standard, bold, arrow | standard | The type of bullet (texture) |
| bullets      | integer | any number > 0    | 1       | How many bullets are fired within single shot |
| capacity     | integer | any number > 0    | 10      | How many bullets can one magazine contain |
| cooldown     | float   | seconds           | 0.5     | Time limit between shots |
| reload       | float   | seconds           | 0.5     | How long it takes to reload the weapon (change magazine) |
| recoil       | float   | any number >= 0.0 | 2.5     | How much subsequent shots will recoil (0.0 being none) |
| damageMin    | integer | any number >= 0   | 1       | Minimal damage this weapon can deal |
| damageMax    | integer | any number >= damageMin | 1 | Maximal damage this weapon can deal |
| magazines    | integer | any number > 0    | 5       | Maximum magazines the player can hold  for this weapon |
| range        | float   | any number >= 0.0 | 0.0 (infinite) | Maximum distance the bullet can travel |
| velocity     | float   | any number >= 0.0 | 0.0     | How fast the bullet will travel |
| laserSight   | boolean | true or false     | false   | Is laser sight enabled for the weapon |
| pierceChance | float   | any number >= 0.0 | 0.0     | The chance bullet will pierce victim's body (1.0 means 100% |
| pierceDamage | float   | any number >= 0.0 | 1.0     | How much the damage will decrease after piercing (1.0 means no change) |
                                               