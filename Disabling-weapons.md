Дополнительные определение для хитмаркера

| Icon |Definition            | ID  | Notes | 
-------|-----------------|-----|-------|
| ![](https://assets.open.mp/assets/images/deathIcons/death-fist.gif) | HITMARKER_WEAPON_FIST | 0   | Урон получен кулаком |
| ![](https://assets.open.mp/assets/images/deathIcons/death-heliBlades.gif) | HITMARKER_DEATH_UNDER_VEHICLE | 50 | Игрок умер под транспортом или от винтов вертолета |
| ![](https://assets.open.mp/assets/images/deathIcons/death-explosion.gif) | HITMARKER_ALL_EXPLOSION | 51 | Игрок умер от взрыва |
| ![](https://assets.open.mp/assets/images/deathIcons/death-m4.gif) | HITMARKER_AIR_VEHICLE_WEAPON_MINIGUN | 52 | Игрок умер от спец оружие воздушного транспорта пулемет |
| ![](https://assets.open.mp/assets/images/deathIcons/death-explosion.gif) | HITMARKER_AIR_VEHICLE_WEAPON_ROCKETS | 53 | Игрок умер от спец оружие воздушного транспорта ракета |



### Usage
```pawn
HitmarkerDisableWeapon(playerid, HITMARKER_AIR_VEHICLE_WEAPON_MINIGUN, true);
```

---
Standard file **a_samp.inc**

| Icon | Name           | Weapon IDs | Definition          |
-------|----------------|------------|---------------------|
| ![](https://assets.open.mp/assets/images/deathIcons/death-fist.gif) | Fist | 0          | - |
| ![](https://assets.open.mp/assets/images/deathIcons/death-brassKnuckles.gif) | Brass Knuckles | 1          | WEAPON_BRASSKNUCKLE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-golfClub.gif) | Golf Club | 2 | WEAPON_GOLFCLUB |
| ![](https://assets.open.mp/assets/images/deathIcons/death-nightstick.gif) | Nite Stick | 3 | WEAPON_NITESTICK |
| ![](https://assets.open.mp/assets/images/deathIcons/death-knife.gif)  | Knife | 4 | WEAPON_KNIFE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-baseballBat.gif) | Baseball Bat | 5 | WEAPON_BAT |
| ![](https://assets.open.mp/assets/images/deathIcons/death-shovel.gif) | Shovel | 6 | WEAPON_SHOVEL |
| ![](https://assets.open.mp/assets/images/deathIcons/death-poolCue.gif) | Pool Cue | 7 | WEAPON_POOLSTICK |
| ![](https://assets.open.mp/assets/images/deathIcons/death-katana.gif) | Katana | 8 | WEAPON_KATANA |
| ![](https://assets.open.mp/assets/images/deathIcons/death-chainsaw.gif) | Chainsaw | 9 | WEAPON_CHAINSAW | 
| ![](https://assets.open.mp/assets/images/deathIcons/death-purpleDildo.gif) | Dildo | 10 | WEAPON_DILDO |
| ![](https://assets.open.mp/assets/images/deathIcons/death-dildo.gif) | Dildo | 11 | WEAPON_DILDO2 |
| ![](https://assets.open.mp/assets/images/deathIcons/death-vibrator.gif) | Vibrator | 12 | WEAPON_VIBRATOR | 
| ![](https://assets.open.mp/assets/images/deathIcons/death-silverVibrator.gif) | Vibrator | 13 | WEAPON_VIBRATOR2 | 
| ![](https://assets.open.mp/assets/images/deathIcons/death-flowers.gif) | Flowers | 14 | WEAPON_FLOWER |
| ![](https://assets.open.mp/assets/images/deathIcons/death-cane.gif) | Cane | 15 | WEAPON_CANE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-grenade.gif) | Grenade | 16 | WEAPON_GRENADE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-tearGas.gif) | Teargas | 17 | WEAPON_TEARGAS |
| ![](https://assets.open.mp/assets/images/deathIcons/death-molotovCocktail.gif) | Molotov Cocktail | 18 | WEAPON_MOLTOV |
| ![](https://assets.open.mp/assets/images/deathIcons/death-9mm.gif) | Colt 45 | 23| WEAPON_COLT45 |
| ![](https://assets.open.mp/assets/images/deathIcons/death-silenced9mm.gif) | Silenced Pistol | 23 | WEAPON_SILENCED |
| ![](https://assets.open.mp/assets/images/deathIcons/death-desertEagle.gif) | Desert Eagle | 24 | WEAPON_DEAGLE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-shotgun.gif) | Shotgun | 25 | WEAPON_SHOTGUN |
| ![](https://assets.open.mp/assets/images/deathIcons/death-sawnoffShotgun.gif) | Sawn-off Shotgun | 26 | WEAPON_SAWEDOFF |
| ![](https://assets.open.mp/assets/images/deathIcons/death-combatShotgun.gif) | Combat Shotgun | 27 | WEAPON_SHOTGSPA |
| ![](https://assets.open.mp/assets/images/deathIcons/death-microSMG-Uzi.gif) | UZI | 28 | WEAPON_UZI |
| ![](https://assets.open.mp/assets/images/deathIcons/death-mp5.gif) | MP5 | 29 | WEAPON_MP5 |
| ![](https://assets.open.mp/assets/images/deathIcons/death-ak47.gif) | AK-47 | 30 | WEAPON_AK47 |
| ![](https://assets.open.mp/assets/images/deathIcons/death-m4.gif) | M4 | 31 | WEAPON_M4 |
| ![](https://assets.open.mp/assets/images/deathIcons/death-tec9.gif) | TEC9 | 32 | WEAPON_TEC9 |
| ![](https://assets.open.mp/assets/images/deathIcons/death-countryRifle.gif) | Rifle | 33 | WEAPON_RIFLE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-sniperRifle.gif) | Sniper Rifle | 34 | WEAPON_SNIPER |
| ![](https://assets.open.mp/assets/images/deathIcons/death-rpg.gif) | Rocket Launcher | 35 | WEAPON_ROCKETLAUNCHER |
| ![](https://assets.open.mp/assets/images/deathIcons/death-hsRocket.gif) | Heat Seeker | 36 | WEAPON_HEATSEEKER |
| ![](https://assets.open.mp/assets/images/deathIcons/death-flameThrower.gif) | Flamethrower | 37 | WEAPON_FLAMETHROWER |
| ![](https://assets.open.mp/assets/images/deathIcons/death-minigun.gif) | Minigun | 38 | WEAPON_MINIGUN | 
| ![](https://assets.open.mp/assets/images/deathIcons/death-satchelCharge.gif) | Satchel Explosives | 39 | WEAPON_SATCHEL |
| ![](https://assets.open.mp/assets/images/deathIcons/death-detonator.gif) | Bomb | 40 | WEAPON_BOMB |
| ![](https://assets.open.mp/assets/images/deathIcons/death-sprayCan.gif) | Spray Can | 41 | WEAPON_SPRAYCAN |
| ![](https://assets.open.mp/assets/images/deathIcons/death-fireExtinguisher.gif) | Fire Extinguisher | 42 | WEAPON_FIREEXTINGUISHER |
| ![](https://assets.open.mp/assets/images/deathIcons/death-camera.gif) | Camera | 43 | WEAPON_CAMERA 
| ![](https://assets.open.mp/assets/images/deathIcons/death-nightVisGoggles.gif) | Night Vision| 44 | - |
| ![](https://assets.open.mp/assets/images/deathIcons/death-thermalGoggles.gif) | Thermal Goggles | 45 | - |
| ![](https://assets.open.mp/assets/images/deathIcons/death-parachute.gif) | Parachute | 46 | WEAPON_PARACHUTE |
| ![](https://assets.open.mp/assets/images/deathIcons/death-vehicle.gif) | Vehicle | 49 | WEAPON_VEHICLE | 
| ![](https://assets.open.mp/assets/images/deathIcons/death-heliBlades.gif) | Helicopter Blades | 50 | 
| ![](https://assets.open.mp/assets/images/deathIcons/death-explosion.gif) | Explosion | 51 | 




