### Relationship framework functions ###

[GetGlobalSyncMode()](#GetGlobalSyncMode)

***

<a name="GetGlobalSyncMode"></a> `Int Function GetGlobalSyncMode()`

Int Function GetGlobalSyncModeChanges()

Int Function GetGlobalSyncModePos(Quest akToken)

Bool Function SetGlobalSyncMode(Quest akToken, Int aiSyncMode)

Bool Function RemoveGlobalSyncMode(Quest akToken)

Int Function GetSyncMode(Actor akNPC, Bool abGetGlobalIfNotFound = True)

Int Function GetSyncModeChanges(Actor akNPC)

Int Function GetSyncModePos(Quest akToken, Actor akNPC)

Bool Function SetSyncMode(Quest akToken, Actor akNPC, Int aiSyncMode = 1)

Bool Function RemoveSyncMode(Quest akToken)

Float Function GetGlobalRelationshipMulti(Int auiFromRelationshipRank, Int auiToRelationshipRank)

Bool Function SetGlobalRelationshipMulti(Quest akToken, Int auiFromRelationshipRank, Int auiToRelationshipRank, Float aiMultiplier)

Float Function GetRelationshipMulti(Actor akNPC, Int auiFromRelationshipRank, Int auiToRelationshipRank, Bool abIsGetGlobalIfNotFound = True)

Bool Function SetRelationshipMulti(Quest akToken, Actor akNPC, Int auiFromRelationshipRank, Int auiToRelationshipRank, Float aiMultiplier)

Float Function GetRelationshipPoints(Actor akNPC)

Float Function ModRelationshipPoints(Actor akNPC, Float auiRelationshipPoints, Bool abIsSurplusCarryingOver = True)

Bool Function SetRelationshipPoints(Actor akNPC, Float auiRelationshipPoints)

Float Function GetRPForNextRank(Actor akNPC)

Float Function GetRPForPreviousRank(Actor akNPC)