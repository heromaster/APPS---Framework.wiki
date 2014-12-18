### Relationship framework functions ###

[GetGlobalSyncMode()](#GetGlobalSyncMode)

[GetGlobalSyncModeChanges()](#GetGlobalSyncModeChanges)

[GetGlobalSyncModePos()](#GetGlobalSyncModePos)

[SetGlobalSyncMode()](#SetGlobalSyncMode)

[RemoveGlobalSyncMode()](#RemoveGlobalSyncMode)

[GetSyncMode()](#GetSyncMode)

[GetSyncModeChanges()](#GetSyncModeChanges)

[GetSyncModePos()](#GetSyncModePos)

[SetSyncMode()](#SetSyncMode)

[RemoveSyncMode()](#RemoveSyncMode)

[GetGlobalRelationshipMulti()](#GetGlobalRelationshipMulti)

[SetGlobalRelationshipMulti()](#SetGlobalRelationshipMulti)

[GetRelationshipMulti()](#GetRelationshipMulti)

[SetRelationshipMulti()](#SetRelationshipMulti)

[GetRelationshipPoints()](#GetRelationshipPoints)

[ModRelationshipPoints()](#ModRelationshipPoints)

[SetRelationshipPoints()](#SetRelationshipPoints)

[GetRPForNextRank()](#GetRPForNextRank)

[GetRPForPreviousRank()](#GetRPForPreviousRank)

***

## Function descriptions ##

#### <a name="GetGlobalSyncMode"></a> GetGlobalSyncMode() ####

`Int Function GetGlobalSyncMode()`

Returns the global sync mode, i.e. the sync mode for actors that do not have custom sync modes.

**Return value:** Int

> Returns an integer corresponding to the global sync mode, as follows:

		0 - disabled
		1 - from vanilla to rs
		2 - from rs to vanilla
		3 - both ways

***

#### <a name="GetGlobalSyncModeChanges"></a> GetGlobalSyncModeChanges() ####

`Int Function GetGlobalSyncModeChanges()`

**Description:** Returns the total amount of changes that have been registered for the global sync mode. Each mod that requests a change to the global sync mode has its request stored as a "change". Only the mod with the highest priority will have its change activated.

**Return value:** Int

Returns the number of changes that have been stored for the global sync mode.

***

<a name="GetGlobalSyncModePos"></a> `Int Function GetGlobalSyncModePos(Quest akToken)`

**Description:** Returns the position of the mod in the priority ladder, i.e. the priority of the mod. akToken is the quest object that registered with the relationship module using RegisterForRelationshipModule().

**Argument: akToken**

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Return value:** Int

Returns an integer number corresponding to the priority of the mod. Higher number means higher priority.

***

<a name="SetGlobalSyncMode"></a> `Bool Function SetGlobalSyncMode(Quest akToken, Int aiSyncMode)`

***

<a name="RemoveGlobalSyncMode"></a> `Bool Function RemoveGlobalSyncMode(Quest akToken)`

***

<a name="GetSyncMode"></a> `Int Function GetSyncMode(Actor akNPC, Bool abGetGlobalIfNotFound = True)`

***

<a name="GetSyncModeChanges"></a> `Int Function GetSyncModeChanges(Actor akNPC)`

***

<a name="GetSyncModePos"></a> `Int Function GetSyncModePos(Quest akToken, Actor akNPC)`

***

<a name="SetSyncMode"></a> `Bool Function SetSyncMode(Quest akToken, Actor akNPC, Int aiSyncMode = 1)`

***

<a name="RemoveSyncMode"></a> `Bool Function RemoveSyncMode(Quest akToken)`

***

<a name="GetGlobalRelationshipMulti"></a> `Float Function GetGlobalRelationshipMulti(Int auiFromRelationshipRank, Int auiToRelationshipRank)`

***

<a name="SetGlobalRelationshipMulti"></a> `Bool Function SetGlobalRelationshipMulti(Quest akToken, Int auiFromRelationshipRank, Int auiToRelationshipRank, Float aiMultiplier)`

***

<a name="GetRelationshipMulti"></a> `Float Function GetRelationshipMulti(Actor akNPC, Int auiFromRelationshipRank, Int auiToRelationshipRank, Bool abIsGetGlobalIfNotFound = True)`

***

<a name="SetRelationshipMulti"></a> `Bool Function SetRelationshipMulti(Quest akToken, Actor akNPC, Int auiFromRelationshipRank, Int auiToRelationshipRank, Float aiMultiplier)`

***

<a name="GetRelationshipPoints"></a> `Float Function GetRelationshipPoints(Actor akNPC)`

***

<a name="ModRelationshipPoints"></a> `Float Function ModRelationshipPoints(Actor akNPC, Float auiRelationshipPoints, Bool abIsSurplusCarryingOver = True)`

***

<a name="SetRelationshipPoints"></a> `Bool Function SetRelationshipPoints(Actor akNPC, Float auiRelationshipPoints)`

***

<a name="GetRPForNextRank"></a> `Float Function GetRPForNextRank(Actor akNPC)`

***

<a name="GetRPForPreviousRank"></a> `Float Function GetRPForPreviousRank(Actor akNPC)`