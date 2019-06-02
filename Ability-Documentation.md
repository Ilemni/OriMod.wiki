# Ability Documentation

This page lists methods and fields pertaining to the Ability class that are exposed to other mods. This page is most useful for getting information about an ability's current states and acting on those

---

## Base Ability class

Field|Type|Default Value|Description
:--|:--|:--|:--
States|enum||Possible states the ability can be in.<br>Inactive = 0<br>Starting = 1<br>Active = 2<br>Ending = 3<br>Failed = 4
State|States|States.Inactive|Current state of the ability
InUse|bool|false|True if State is neither State.Inactive nor State.Failed, false otherwise

Method|Returns|Parameters|Description
:--|:--|:--|:--
IsState|bool|param States[]|True if State is any of the provided States

---

## ChargeDash class (inherits from Ability)

Field|Type|Default Value|Description
:--|:--|:--|:--
Npc|byte|255|ID of the NPC that the player is targeting in ChargeDash. 0-199 if a valid NPC, 255 if not targeting any NPCs

## Stomp class (inherits from Ability)
Field|Type|Default Value|Description
:--|:--|:--|:--
Proj|ModProjectile|null|ModProjectile used by stomp to damage enemies while State is either Active or Ending<br>- Ending makes the projectile significantly larger