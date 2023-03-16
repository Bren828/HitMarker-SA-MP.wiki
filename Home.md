# HitMarker
A hitmarker is the little x that pops up in your crosshairs when one of your bullets hits someone in samp

## Main features
* Изменение цвета хитмаркера при попадании в разные части тела игрока, транспорта, и при полном убийстве игрока.
* Отключение хитмаркера для всех видов оружия, включая спец оружие воздушного транспорта.
* Установка определенного звука при попадании.
* Настройка положение и размера хитмаркера.
* Включение/Выключение индикации попадания по игроку и по транспорту.

## Reference

* [Functions](https://github.com/Bren828/HitMarker-SA-MP/wiki/Functions)
* [Definition](https://github.com/Bren828/HitMarker-SA-MP/wiki)
  * [Color change](https://github.com/Bren828/HitMarker-SA-MP/wiki/Color-change)
  * [Disabling weapons](https://github.com/Bren828/HitMarker-SA-MP/wiki/disabling-weapons)
  * [Change position](https://github.com/Bren828/HitMarker-SA-MP/wiki/Change-position)
* [All Definition](https://github.com/Bren828/HitMarker-SA-MP/wiki/All-Definition)


## Download
* [HitMarker](https://github.com/Bren828/HitMarker-SA-MP/releases)

## Installation

Include in your code and begin using the library:
```pawn
#include <hitmarker>
```

## Example

```pawn
CMD:Hitmarker(playerid)
{
    if(HitmarkerStatus(playerid) == false) // Узнаем состояние хитмаркера
    {
        // Включаем хитмаркер
        HitmarkerEnabled(playerid);

        // Setting the hit colors
        HitmarkerColor(playerid, HITMARKER_BODYPART_TORSO, 0xFFFFFFFF);
        HitmarkerColor(playerid, HITMARKER_BODYPART_GROIN, 0x7CFC00FF);
        HitmarkerColor(playerid, HITMARKER_BODYPART_LEFT_ARM, 0xFFA500FF);
        HitmarkerColor(playerid, HITMARKER_BODYPART_RIGHT_ARM, 0xFFD700FF);
        HitmarkerColor(playerid, HITMARKER_BODYPART_LEFT_LEG, 0x00BFFFFF);
        HitmarkerColor(playerid, HITMARKER_BODYPART_RIGHT_LEG, 0x00FFFFFF);
        HitmarkerColor(playerid, HITMARKER_BODYPART_HEAD, 0xFF00FFFF);

        HitmarkerColor(playerid, HITMARKER_KILLSHOTS, 0xFF0000FF);
        HitmarkerColor(playerid, HITMARKER_VEHICLE_DAMAGE, 0xB03060FF);

        // Включаем индикацию урона по транспорту
        HitmarkerEnableVehicleDamage(playerid, true);

        // Отключаем индикацию урона оружием (ID: 5) - Бейсбольная бита
        HitmarkerDisableWeapon(playerid, WEAPON_BAT, true);

        // Отключаем индикацию урона наносимого воздушным транспортом при помощи пулемета
        HitmarkerDisableWeapon(playerid, HITMARKER_AIR_VEHICLE_WEAPON_MINIGUN, true);

        GameTextForPlayer(playerid, "Hitmarker ~g~~h~On", 1200, 4);
    }
    else 
    {
        // Выключаем хитмаркер
        HitmarkerDisable(playerid);
        GameTextForPlayer(playerid, "Hitmarker ~r~~h~Off", 1200, 4);
    }
    return 1;
}
```