# Ability Documentation

This page lists methods and fields pertaining to the Ability class that are exposed to other mods. This page is most useful for getting information about an ability's current states and acting on those

Field|Type|Default Value|Description
:--|:--|:--|:--
States|enum||Possible states the ability can be in.<br>Inactive = 0<br>Starting = 1<br>Active = 2<br>Ending = 3<br>Failed = 4
State|States|States.Inactive|Current state of the ability
InUse|bool|false|True if State is neither State.Inactive nor State.Failed, false otherwise

Method|Returns|Parameters|Description
:--|:--|:--|:--
IsState|bool|param States[]|True if State is any of the provided States