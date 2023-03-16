
#### HitmarkerEnabled(playerid)
> Enable hitmarker
> * `playerid` - The ID of the player

#### HitmarkerDisable(playerid)
> Disable hitmarker
> * `playerid` - The ID of the player
  
#### bool:HitmarkerStatus(playerid)
> Check hitmarker status
> * `playerid` - The ID of the player
> * Return (true) if enabled or (false) if disabled
  
#### HitmarkerColor(playerid, type, color)
> Change hitmarker color
> * `playerid` - The ID of the player
> * `type` - [Color definition](https://github.com/Bren828/HitMarker-SA-MP/wiki/Color-change)
> * `color` - The color to set. Supports alpha values.

#### GetHitmarkerColor(playerid, type)
> Узнать текущий цвет хитмаркера
> * `playerid` - The ID of the player
> * `type` - [Color definition](https://github.com/Bren828/HitMarker-SA-MP/wiki/Color-change)
> * Returns the color

#### HitmarkerDisableWeapon(playerid, weaponid, bool:disable)
> Выключить хитмаркер для определенного оружия
> * `playerid` - The ID of the player
> * `weaponid` - [Weapon IDs](https://github.com/Bren828/HitMarker-SA-MP/wiki/disabling-weapons)
> * `disable` - `true` to disable / `false` to enable
> * **При отключении огневого оружия, отключается оружие (ID: 18, 37)**
> * **При отключении взрывного оружия, отключается оружие (ID: 16, 35, 36, 39, 51) Не распространяется на воздушный транспорт.**

#### GetHitmarkerDisabledWeapon(playerid, weaponid)
> Узнать статус хитмаркера у определенного оружия
> * `playerid` - The ID of the player
> * `weaponid` - [Weapon IDs](https://github.com/Bren828/HitMarker-SA-MP/wiki/disabling-weapons)
> * Return (true) if disabled or (false) if enabled

#### HitmarkerSoundDamage(playerid, soundid)
> Включить звук попадания
> * `playerid` - The ID of the player
> * `soundid` - Sound IDs

#### GetHitmarkerSoundDamage(playerid)
> Узнать текущий звук попадания
> * `playerid` - The ID of the player
> * Returns sound ID

#### HitmarkerPosition(playerid, crosshair_type, Float:x, Float:y, Float:size_x, Float:size_y)
> Изменить положение хитмаркера 
> * `playerid` - The ID of the player
> * `crosshair_type` - [Position determination](https://github.com/Bren828/HitMarker-SA-MP/wiki/Change-position)
> * `Float:x` - The X (left/right) coordinate to create the textdraw at.
> * `Float:y` - The Y (up/down) coordinate to create the textdraw at.
> * `Float:size_x` - Width
> * `Float:size_y` - Height 

#### GetHitmarkerPosition(playerid, crosshair_type, &Float:x, &Float:y, &Float:size_x, &Float:size_y)
> Узнать текущие положение хитмаркера
> * `playerid` - The ID of the player
> * `crosshair_type` - [Position determination](https://github.com/Bren828/HitMarker-SA-MP/wiki/Change-position)
> * `&Float:x` - The X (left/right) coordinate
> * `&Float:y` - The Y (up/down) coordinate
> * `&Float:size_x` - Width
> * `&Float:size_y` - Height 

#### HitmarkerEnablePlayerDamage(playerid, bool:enable)
> Включить индикацию урона по игроку
> * `playerid` - The ID of the player
> * `enable` - `true` to enable / `false` to disable
> * По стандарту включено

#### GetHitmarkerEnablePlayerDamage(playerid)
> Узнать статус индикации урона по игроку
> * `playerid` - The ID of the player
> * Return (true) if enabled or (false) if disabled

#### HitmarkerEnableVehicleDamage(playerid, bool:enable)
> Включить индикацию урона по транспорту
> * `playerid` - The ID of the player
> * `enable` - `true` to enable / `false` to disable

#### GetHitmarkerEnableVehicleDamage(playerid)
> Узнать статус индикации урона по транспорту
> * `playerid` - The ID of the player
> * Return (true) if enabled or (false) if disabled