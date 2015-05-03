### Relationship framework functions ###

[GetGlobalSyncMode()](#GetGlobalSyncMode)

[GetGlobalSyncModeChanges()](#GetGlobalSyncModeChanges)

[GetGlobalSyncModePriority()](#GetGlobalSyncModePriority)

[SetGlobalSyncMode()](#SetGlobalSyncMode)

[RemoveGlobalSyncMode()](#RemoveGlobalSyncMode)

[GetSyncMode()](#GetSyncMode)

[GetSyncModeChanges()](#GetSyncModeChanges)

[GetSyncModePriority()](#GetSyncModePriority)

[SetSyncMode()](#SetSyncMode)

[RemoveSyncMode()](#RemoveSyncMode)

[GetGlobalRelationshipMulti()](#GetGlobalRelationshipMulti)

[GetGlobalRelationshipMultiPriority()](#GetGlobalRelationshipMultiPriority)

[SetGlobalRelationshipMulti()](#SetGlobalRelationshipMulti)

[SetGlobalRelationshipMultis()](#SetGlobalRelationshipMultis)

[RemoveGlobalRelationshipMulti()](#RemoveGlobalRelationshipMulti)

[RemoveGlobalRelationshipMultis()](#RemoveGlobalRelationshipMultis)

[GetRelationshipMulti()](#GetRelationshipMulti)

[GetRelationshipMultiPriority()](#GetRelationshipMultiPriority)

[SetRelationshipMulti()](#SetRelationshipMulti)

[SetRelationshipMultis()](#SetRelationshipMultis)

[RemoveRelationshipMulti()](#RemoveRelationshipMulti)

[RemoveRelationshipMultis()](#RemoveRelationshipMultis)

[CreatePrivateGroup()](#CreatePrivateGroup)

[CreatePublicGroup()](#CreatePublicGroup)

[DeletePrivateGroup()](#DeletePrivateGroup)

[DeletePublicGroup()](#DeletePublicGroup)

[IsPublicGroupCreated()](#IsPublicGroupCreated)

[AddToPrivateGroup()](#AddToPrivateGroup)

[AddToPublicGroup()](#AddToPublicGroup)

[RemoveFromPrivateGroup()](#RemoveFromPrivateGroup)

[RemoveFromPublicGroup()](#RemoveFromPublicGroup)

GetPrivateGroupMembers()

GetPublicGroupMembers()

[ModPrivateGroupRS()](#ModPrivateGroupRS)

[ModPublicGroupRS()](#ModPublicGroupRS)

[LinkPrivateGroupWithGV()](#LinkPrivateGroupWithGV)

[LinkPublicGroupWithGV()](#LinkPublicGroupWithGV)

[GetRelationshipPoints()](#GetRelationshipPoints)

[WouldGiveRP()](#WouldGiveRP)

[ModRelationshipPoints()](#ModRelationshipPoints)

[SetRelationshipPoints()](#SetRelationshipPoints)

[GetRPForNextRank()](#GetRPForNextRank)

[GetRPForPreviousRank()](#GetRPForPreviousRank)

***

## Function descriptions ##

#### <a name="GetGlobalSyncMode"></a> GetGlobalSyncMode() ####

`Int Function GetGlobalSyncMode()`

Returns the global sync mode, i.e. the sync mode for actors that do not have custom sync modes.

**Return value:** `Int`

An integer corresponding to the global sync mode, as follows:

		0 - disabled
		1 - from vanilla to rs
		2 - from rs to vanilla
		3 - both ways

**Example:**

```papyrus
    APPS_FW_Relationship Property RS Auto
    Actor Property AmrenRef Auto
    Quest Property MyToken Auto ;Quest property to the script which registered with the framework

    Function MyFunc()
        If(RS.GetGlobalSyncMode() < 3)
            SetSyncMode(MyToken, Amren, 3)
        EndIf
    EndFunction
```

***

#### <a name="GetGlobalSyncModeChanges"></a> GetGlobalSyncModeChanges() ####

`Int Function GetGlobalSyncModeChanges()`

Returns the total amount of changes that have been registered for the global sync mode. Each mod that requests a change to the global sync mode has its request stored as a "change". Only the mod with the highest priority will have its change activated.

**Return value:** `Int` 

The number of changes that have been stored for the global sync mode.

**Example:**

```papyrus
    APPS_FW_Relationship Property RS Auto
    Actor Property AmrenRef Auto
    Quest Property MyToken Auto ;Quest property to the script which registered with the framework

    Function MyFunc()
        If(RS.GetGlobalSyncModeChanges == 0)
            SetGlobalSyncMode(MyToken, 3)
        EndIf
    EndFunction
```

***

#### <a name="GetGlobalSyncModePriority"></a> GetGlobalSyncModePriority() ####

`Int Function GetGlobalSyncModePriority(Quest akToken)`

Returns the mod's priority in setting the global sync mode. Normally, only the top-priority mod is allowed to modify the global sync mode.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Return value:** `Int`

An integer number corresponding to the priority of the mod. Higher number means higher priority.

***

#### <a name="SetGlobalSyncMode"></a> SetGlobalSyncMode() ####

`Bool Function SetGlobalSyncMode(Quest akToken, Int aiSyncMode)`

Attempts to set the global sync mode to the value defined by `aiSyncMode`. If the mod has highest priority, it will be set as requested. Otherwise, it will be registered and will be set if and when the mod gets highest priority.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Argument:** `aiSyncMode`

An integer number corresponding to the sync mode that the mod wants to set, as follows:

		0 - disabled
		1 - from vanilla to rs
		2 - from rs to vanilla
		3 - both ways
		
**Return value:** `Bool`

True if the global sync mode has been changed to the value requested or (if the mod has not highest priority) the request has been registered successfully.

False if there was an error, e.g. an invalid sync mode was requested or the mod wasn't registered with the relationship framework.

***

#### <a name="RemoveGlobalSyncMode"></a> RemoveGlobalSyncMode() ####

`Bool Function RemoveGlobalSyncMode(Quest akToken)`

Removes the mod's request to change the global sync mode. This function will also remove the mod from the priority list for global sync mode. If the mod had highest priority, then the sync mode will be set to the value set by the new highest priority mod.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Return value:** `Bool`

True if the mod's changes to the global sync mode were successfully removed.

False if the removal was unsuccessful, e.g. the mod wasn't registered with the relationship framework or the mod hadn't requested any changes in the first place.

***

#### <a name="GetSyncMode"></a> GetSyncMode() ####

`Int Function GetSyncMode(Actor akNPC, Bool abGetGlobalIfNotFound = True)`

Returns the sync mode that has been set especially for the actor `akNPC`.

**Argument:** `akNPC`

The actor that we want to know the sync mode for.

**Optional Argument:** `abGetGlobalIfNotFound`

_Default value:_ True

If `akNPC` has no special sync mode set, leaving `abGetGlobalIfNotFound` to True will make the function return the global sync mode, since `akNPC` will in fact use the global sync mode in this case.

Conversely, if `abGetGlobalIfNotFound` is changed to False, the function will return -1.

**Return value:** `Int`

An integer corresponding to the `akNPC`'s sync mode, as follows:

		-1 - not set
		 0 - disabled
		 1 - from vanilla to rs
		 2 - from rs to vanilla
		 3 - both ways

***

#### <a name="GetSyncModeChanges"></a> GetSyncModeChanges() ####

`Int Function GetSyncModeChanges(Actor akNPC)`

Returns the total amount of changes that have been registered for `akNPC`'s sync mode. Each mod that requests a change to the actor's sync mode has its request stored as a "change". Only the mod with the highest priority will have its change activated.

**Argument:** `akNPC`

The actor that we want to know the sync mode for.

**Return value:** `Int` 

The number of changes that have been stored for `akNPC`'s sync mode.

***

#### <a name="GetSyncModePriority"></a> GetSyncModePriority() ####

`Int Function GetSyncModePriority(Quest akToken, Actor akNPC)`

Returns the mod's priority in setting `akNPC`'s sync mode. Normally, only the top-priority mod is allowed to modify the actor's sync mode.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose sync mode we want to know the priority for.

**Return value:** `Int`

An integer number corresponding to the priority of the mod. Higher number means higher priority.

***

#### <a name="SetSyncMode"></a> SetSyncMode() ####

`Bool Function SetSyncMode(Quest akToken, Actor akNPC, Int aiSyncMode = 1)`

Attempts to set `akNPC`'s sync mode to the value defined by `aiSyncMode`. If the mod has highest priority, it will be set as requested. Otherwise, it will be registered and will be set if and when the mod gets highest priority.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose sync mode we are attempting to set.

**Optional Argument:** `aiSyncMode`

_Default value:_ 1

An integer number corresponding to the sync mode that the mod wants to set, as follows:

		0 - disabled
		1 - from vanilla to rs
		2 - from rs to vanilla
		3 - both ways
		
**Return value:** `Bool`

True if the actor's sync mode has been changed to the value requested or (if the mod has not highest priority) the request has been registered successfully.

False if there was an error, e.g. an invalid sync mode was requested or the mod wasn't registered with the relationship framework.

***

#### <a name="RemoveSyncMode"></a> RemoveSyncMode() ####

`Bool Function RemoveSyncMode(Quest akToken, Actor akNPC)`

Removes the mod's request to change `akNPC`'s sync mode. This function will also remove the mod from the priority list for this actor's sync mode. If the mod had highest priority, then the sync mode will be set to the value set by the new highest priority mod.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose sync mode we are attempting to remove our change request for.

**Return value:** `Bool`

True if the mod's changes to the actor's sync mode were successfully removed.

False if the removal was unsuccessful, e.g. the mod wasn't registered with the relationship framework or the mod hadn't requested any changes in the first place.

***

#### <a name="GetGlobalRelationshipMulti"></a> GetGlobalRelationshipMulti() ####

`Float Function GetGlobalRelationshipMulti(Int aiFromRelationshipRank, Int aiToRelationshipRank)`

Returns the global relationship multiplier affecting progress from stage `aiFromRelationshipRank` to stage `aiToRelationshipRank`.

**Argument:** `aiFromRelationshipRank`

An integer representing the "from" stage we are interested in. For example, if we want to get the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 1.

**Argument:** `aiToRelationshipRank`

An integer representing the "to" stage we are interested in. For example, if we want to get the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 2.

**Return value:** `Float`

A float number equal to the value of the multiplier.

***

#### <a name="GetGlobalRelationshipMultiPriority"></a> GetGlobalRelationshipMultiPriority() ####

`Int Function GetRelationshipMultiPriority(Quest akToken)`

Returns the mod's priority in setting the relationship multiplier for the specified actor.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Return value:** `Int`

An integer number corresponding to the priority of the mod. Higher number means higher priority.

***

#### <a name="SetGlobalRelationshipMulti"></a> SetGlobalRelationshipMulti() ####

`Bool Function SetGlobalRelationshipMulti(Quest akToken, Int aiFromRelationshipRank, Int aiToRelationshipRank, Float auiMultiplier)`

Attempts to set the global relationship multiplier affecting progress from stage `aiFromRelationshipRank` to stage `aiToRelationshipRank`. If the mod has highest priority, it will be set as requested. Otherwise, it will be registered and will be set if and when the mod gets highest priority.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `aiFromRelationshipRank`

An integer representing the "from" stage we are interested in. For example, if we want to set the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 1.

**Argument:** `aiToRelationshipRank`

An integer representing the "to" stage we are interested in. For example, if we want to set the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 2.

**Argument:** `auiMultiplier`

A float number equal to the value that we wish to assign to the global multiplier in question.

**Return value:** `Bool`

True if the global multiplier has been changed to the value requested or (if the mod has not highest priority) the request has been registered successfully.

False if there was an error, e.g. an invalid argument was passed or the mod wasn't registered with the relationship framework.

***

#### <a name="SetGlobalRelationshipMultis"></a> SetGlobalRelationshipMultis() ####

`Bool Function SetGlobalRelationshipMultis(Quest akToken, Float[] auiMultiplier)`

Attempts to set all of the submitted relationship multipliers affecting progress from one stage to the other using a float array. If the mod has highest priority, the multipliers will be set as requested. Otherwise, they will be registered and set if and when the mod gets highest priority.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `auiMultipliers`

A float array which must contain exactly 20 elements. Each element represent a stage to stage multiplier as following:

<sub>_Array[0] => Stage 0 to Stage 1_  
_Array[1] => Stage 1 to Stage 2_  
_Array[2] => Stage 2 to Stage 3_  
_Array[3] => Stage 3 to Stage 4_  
_Array[4] => Stage 4 to Stage 5_  
_Array[5] => Stage 5 to Stage 4_  
_Array[6] => Stage 4 to Stage 3_  
_Array[7] => Stage 3 to Stage 2_  
_Array[8] => Stage 2 to Stage 1_  
_Array[9] => Stage 1 to Stage 0_  
_Array[10] => Stage 0 to Stage -1_  
_Array[11] => Stage -1 to Stage -2_  
_Array[12] => Stage -2 to Stage -3_  
_Array[13] => Stage -3 to Stage -4_  
_Array[14] => Stage -4 to Stage -5_  
_Array[15] => Stage -5 to Stage -4_  
_Array[16] => Stage -4 to Stage -3_  
_Array[17] => Stage -3 to Stage -2_  
_Array[18] => Stage -2 to Stage -1_  
_Array[19] => Stage -1 to Stage 0_  </sub>

*_Note:_* If you don't want to change the multipliers for certain stages, just leave them to 0.0. The framework recognizes 0.0 values as an indication to keep the original value (either the default value or the value that was set by the higher-ranking mod).

**Return value:** `Bool`

True if the global multipliers have been changed to the values requested or (if the mod has not highest priority) the request has been registered successfully.

False if there was an error, e.g. an invalid argument inside the float array was passed or the mod wasn't registered with the relationship framework.

**Example**

```papyrus
    Float[] MyMultipliers = New Float[20]
    
    MyMultipliers[5] = 0.666 ;Stage 5 to stage 4
    MyMultipliers[6] = 0.123 ;Stage 4 to stage 3
    MyMultipliers[7] = 0.314 ;Stage 3 to stage 2
    MyMultipliers[8] = 2.1 ;Stage 2 to stage 1
    MyMultipliers[9] = 0.42 ;Stage 1 to stage 0
    ;All the other values are initialized to 0.0 so you don't need to set them explictly.
    
    RS.SetRelationshipMultis(Self, MyMultipliers)
```

***

#### <a name="RemoveGlobalRelationshipMulti"></a> RemoveGlobalRelationshipMulti() ####

`Bool Function RemoveGlobalRelationshipMulti(Quest akToken, Int aiFromRelationshipRank, Int aiToRelationshipRank, Bool abVerbose = True)`

Attempts to remove the global relationship multiplier from the given stage `aiFromRelationshipRank` to stage `aiToRelationshipRank`.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `aiFromRelationshipRank`

An integer representing the "from" stage we are interested in. For example, if we want to remove the multiplier affecting progress from stage 1 to stage 2, then aiFromRelationshipRank would be set to 1.

**Argument:** `aiToRelationshipRank`

An integer representing the "to" stage we are interested in. For example, if we want to remove the multiplier affecting progress from stage 1 to stage 2, then aiToRelationshipRank would be set to 2.

**Optional Argument:** `abVerbose`

Usually you don't want to set this argument to False because that would skip logging information.

_Default value:_ True

**Return value:** `Bool``

True if the global multiplier was removed successfully.

False if there was an error, e.g. the multiplier didn't exist or invalid arguments for `aiToRelationshipRank` or `aiFromRelationshipRank` passed

**Example**

```papyrus
RS.RemoveGlobalRelationshipMulti(Token, 1, 2)
```

***

#### <a name="RemoveGlobalRelationshipMultis"></a> RemoveGlobalRelationshipMultis() ####

`Float Function RemoveGlobalRelationshipMultis(Quest akToken)`

Attempts to remove all of the global relationship multipliers which were changed by your mod.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Return value:** `Float``

Returns a float array containing all of the values that had been changed by your mod.

**Example**

```papyrus
Float[] MyReturnArray = RS.RemoveGlobalRelationshipMultis(Token)
```

***

#### <a name="GetRelationshipMulti"></a> GetRelationshipMulti() ####

`Float Function GetRelationshipMulti(Actor akNPC, Int aiFromRelationshipRank, Int aiToRelationshipRank, Bool abGetGlobalIfNotFound = True)`

Returns the special relationship multiplier affecting `akNPC`'s progress from stage `aiFromRelationshipRank` to stage `aiToRelationshipRank`.

**Argument:** `akNPC`

The actor whose relationship multipliers we are interested in.

**Argument:** `aiFromRelationshipRank`

An integer representing the "from" stage we are interested in. For example, if we want to get the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 1.

**Argument:** `aiToRelationshipRank`

An integer representing the "to" stage we are interested in. For example, if we want to get the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 2.

**Optional Argument:** `abGetGlobalIfNotFound`

_Default value:_ True

If `akNPC` has no special multipliers set, leaving `abGetGlobalIfNotFound` to True will make the function return the global multiplier, since `akNPC` will in fact use the global multiplier in this case.

Conversely, if `abGetGlobalIfNotFound` is changed to False, the function will return -1.

**Return value:** `Float`

If successfull, will return a float number equal to the value of the multiplier.

If unsuccessful, will return -1.

***

#### <a name="GetRelationshipMultiPriority"></a> GetRelationshipMultiPriority() ####

`Int Function GetRelationshipMultiPriority(Quest akToken, Actor akNPC)`

Returns the mod's priority in setting the relationship multiplier for the specified actor.

**Argument:** `akToken`

The quest object that registered with the relationship module using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose relationship multiplier we want to know the priority for.

**Return value:** `Int`

An integer number corresponding to the priority of the mod. Higher number means higher priority.

***

#### <a name="SetRelationshipMulti"></a> SetRelationshipMulti() ####

`Bool Function SetRelationshipMulti(Quest akToken, Actor akNPC, Int aiFromRelationshipRank, Int aiToRelationshipRank, Float auiMultiplier)`

Attempts to set the relationship multiplier affecting `akNPC`'s progress from stage `aiFromRelationshipRank` to stage `aiToRelationshipRank`. If the mod has highest priority, it will be set as requested. Otherwise, it will be registered and will be set if and when the mod gets highest priority.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose relationship multiplier we want to set.

**Argument:** `aiFromRelationshipRank`

An integer representing the "from" stage we are interested in. For example, if we want to set the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 1.

**Argument:** `aiToRelationshipRank`

An integer representing the "to" stage we are interested in. For example, if we want to set the multiplier affecting progress from stage 1 to stage 2, then `aiFromRelationshipRank` would be set to 2.

**Argument:** `auiMultiplier`

A float number equal to the value that we wish to assign to the multiplier in question.

**Return value:** `Bool`

True if the actor's multiplier has been changed to the value requested or (if the mod has not highest priority) the request has been registered successfully.

False if there was an error, e.g. an invalid argument was passed or the mod wasn't registered with the relationship framework.

***

#### <a name="SetRelationshipMultis"></a> SetRelationshipMultis() ####

`Bool Function SetRelationshipMultis(Quest akToken, Actor akNPC, Float[] auiMultiplier)`

Attempts to set all of the submitted relationship multipliers affecting `akNPC`s progress from one stage to the other using a float array. If the mod has highest priority, the multipliers will be set as requested. Otherwise, they will be registered and set if and when the mod gets highest priority.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose relationship multiplier we want to set.

**Argument:** `auiMultipliers`

A float array which must contain exactly 20 elements. Each element represent a stage to stage multiplier as following:

<sub>_Array[0] => Stage 0 to Stage 1_  
_Array[1] => Stage 1 to Stage 2_  
_Array[2] => Stage 2 to Stage 3_  
_Array[3] => Stage 3 to Stage 4_  
_Array[4] => Stage 4 to Stage 5_  
_Array[5] => Stage 5 to Stage 4_  
_Array[6] => Stage 4 to Stage 3_  
_Array[7] => Stage 3 to Stage 2_  
_Array[8] => Stage 2 to Stage 1_  
_Array[9] => Stage 1 to Stage 0_  
_Array[10] => Stage 0 to Stage -1_  
_Array[11] => Stage -1 to Stage -2_  
_Array[12] => Stage -2 to Stage -3_  
_Array[13] => Stage -3 to Stage -4_  
_Array[14] => Stage -4 to Stage -5_  
_Array[15] => Stage -5 to Stage -4_  
_Array[16] => Stage -4 to Stage -3_  
_Array[17] => Stage -3 to Stage -2_  
_Array[18] => Stage -2 to Stage -1_  
_Array[19] => Stage -1 to Stage 0_  </sub>

*_Note:_* If you don't want to change the multipliers for certain stages, just leave them to 0.0. The framework recognizes 0.0 values as an indication to keep the original value (either the default value or the value that was set by the higher-ranking mod).

**Return value:** `Bool`

True if the actor's multipliers has been changed to the values requested or (if the mod has not highest priority) the request has been registered successfully.

False if there was an error, e.g. an invalid argument was passed or the mod wasn't registered with the relationship framework.

**Example**

```papyrus
    Float[] MyMultipliers = New Float[20]
    
    MyMultipliers[5] = 0.666 ;Stage 5 to stage 4
    MyMultipliers[6] = 0.123 ;Stage 4 to stage 3
    MyMultipliers[7] = 0.314 ;Stage 3 to stage 2
    MyMultipliers[8] = 2.1 ;Stage 2 to stage 1
    MyMultipliers[9] = 0.42 ;Stage 1 to stage 0
    ;All the other values are initialized to 0.0 so you don't need to set them explictly.
    
    RS.SetRelationshipMultis(Self, BalgruufRef, MyMultipliers)
```

***

#### <a name="RemoveRelationshipMulti"></a> RemoveRelationshipMulti() ####

`Bool Function RemoveRelationshipMulti(Quest akToken, Actor akNPC, Int aiFromRelationshipRank, Int aiToRelationshipRank, Bool abVerbose = True)`

Attempts to remove the actor's relationship multiplier from the given stage `aiFromRelationshipRank` to stage `aiToRelationshipRank`.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose relationship multiplier we want to remove.

**Argument:** `aiFromRelationshipRank`

An integer representing the "from" stage we are interested in. For example, if we want to remove the multiplier affecting progress from stage 1 to stage 2, then aiFromRelationshipRank would be set to 1.

**Argument:** `aiToRelationshipRank`

An integer representing the "to" stage we are interested in. For example, if we want to remove the multiplier affecting progress from stage 1 to stage 2, then aiToRelationshipRank would be set to 2.

**Optional Argument:** `abVerbose`

Usually you don't want to set this argument to False because that would skip logging information.

_Default value:_ True

**Return value:** `Bool``

True if the multiplier on the actor was removed successfully.

False if there was an error, e.g. the multiplier didn't exist or invalid arguments for `aiToRelationshipRank` or `aiFromRelationshipRank` passed

**Example**

`RS.RemoveGlobalRelationshipMulti(Token, MikaelRef, 1, 2)`

***

#### <a name="RemoveRelationshipMultis"></a> RemoveRelationshipMultis() ####

`Bool Function RemoveRelationshipMultis(Quest akToken, Actor akNPC)`

Attempts to remove the actor's relationship multipliers which were changed by your mod.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `akNPC`

The actor whose relationship multipliers we want to remove.

**Return value:** `Float``

Returns a float array containing all of the values that had been changed on the actor by your mod.

**Example**

`Float[] MyReturnArray = RS.RemoveGlobalRelationshipMultis(Token, MikaelRef)`

***

#### <a name="GetRelationshipPoints"></a> GetRelationshipPoints() ####

`Float Function GetRelationshipPoints(Actor akNPC)`

Returns `akNPC`'s RP (short for Relationship Points). These points register the actors progression in the relationship ladder. More points means better relationship.

**Argument:** `akNPC`

The actor whose RP we want to know.

**Return value:** `Float`

If successfull, will return a float number equal to the actor's RP.

If unsuccessful, will return -500.0.

***

#### <a name="WouldGiveRP"></a> WouldGiveRP() ####

`WouldGiveRP(Actor akNPC, Float afRelationshipPoints, Bool abIsSurplusCarryingOver = True)`

This function is given an amount `afRelationshipPints` of RP and it returns the actual amount of RP the actor would end up receiving after factoring in all affecting parameters (e.g. multipliers).

**Argument:** `akNPC`

The actor that we want to test.

**Optional argument:** `abIsSurplusCarryingOver`
Should the surplus carried over or not.

_Default value:_ True
**Return value:** `Float``

The amount of RP which would be given.

**Example**

    If(RS.GetRelationshipPoints(akSpeaker) < 150)
        If(RS.WouldGiveRP(akSpeaker, 25.0 + RS.GetRelationshipPoints(akSpeaker)) >= 150)
                    RS.SetRelationshipPoints(akSpeaker, 150)
                Else
                    RS.ModRelationshipPoints(akSpeaker, 25.0))
                EndIf
        EndIf
    EndIf

***

#### <a name="CreatePrivateGroup"></a> CreatePrivateGroup() ####

`Bool Function CreatePrivateGroup(Quest akToken, String asGroupName)`

Creates a private group which is only accessible by the mod who created it. A group represents a collection of actors where the same amount of RP will be given to every member of the group.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `asGroupName`

The name of the group which should be created.

**Return Value:** `Bool`

Returns True if the group was created.

Returns False if the mod was not registered or the group already exists.

#### <a name="CreatePublicGroup"></a> CreatePublicGroup() ####

`Bool Function CreatePublicGroup(String asGroupName)`

Creates a public group which is accessible by every mod which is using the framework. A group represents a collection of actors where the same amount of RP will be given to every member of the group.

**Argument:** `asGroupName`

The name of the group which should be created.

**Return Value:** `Bool`

Returns True if the group was created.

Returns False if the group already exists.

***

#### <a name="DeletePrivateGroup"></a> DeletePrivateGroup() ####

`Bool Function DeletePrivateGroup(Quest akToken, String asGroupName)`

Deletes a private group. All actors will also be removed from this group.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `asGroupName`

The name of the group which should be deleted.

**Return Value:** `Bool`

Returns True if the group was deleted successfully.

Returns False if the mod was not registered or the group did not exist.

***

#### <a name="DeletePublicGroup"></a> DeletePublicGroup() ####

`Bool Function DeletePublicGroup(String asGroupName)`

Deletes a public group. All actors will also be removed from this group.  Take note that other mods might rely on this group so use this function carefully.

**Argument:** `asGroupName`

The name of the group which should be deleted.

**Return Value:** `Bool`

Returns True if the group was deleted successfully.

Returns False if the group did not exist.

***

#### <a name="IsPublicGroupCreated"></a> IsPublicGroupCreated() ####

`Bool Function IsPublicGroupCreated(String asGroupName)`

Checks if a group does already exist.

**Argument:** `asGroupName`

The name of the group which should be checked for.

**Return Value:** `Bool`

Returns True if the group exists.

Returns False if the group does not exist.

***

#### <a name="AddToPrivateGroup"></a> AddToPrivateGroup() ####

`Bool Function AddToPrivateGroup(Quest akToken, String asGroupName, Actor akNPC)`

Adds an actor to the specified private group.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `asGroupName`

The name of the group where the actor should be added. An actor can be in multiple groups but can only appear once in a given group.

**Argument:** `akNPC`

The actor we want to add to the group. Only unique actors can be added.

**Return Value:** `Bool`

Returns True if the actor was added to the group.

Returns False if the mod was not registered, the group does not exist or the actor already exists in this group.

***

#### <a name="AddToPublicGroup"></a> AddToPublicGroup() ####

`Bool Function AddToPublicGroup(String asGroupName, Actor akNPC)`

Adds an actor to the specified public group.

**Argument:** `asGroupName`

The name of the group where the actor should be added. An actor can be in multiple groups but can only appear once in a given group.

**Argument:** `akNPC`

The actor we want to add to the group. Only unique actors can be added.

**Return Value:** `Bool`

Returns True if the actor was added to the group.

Returns False if the group does not exist or the actor already exists in this group.

***

#### <a name="RemoveFromPrivateGroup"></a> RemoveFromPrivateGroup() ####

`Bool Function RemoveFromPrivateGroup(Quest akToken, String asGroupName, Actor akNPC)`

Removes an actor from the specified private group.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `asGroupName`

The name of the group where the actor should be removed from.

**Argument:** `akNPC`

The actor we want to remove from the group.

**Return Value:** `Bool`

Returns True if the actor was removed from the group.

Returns False if the mod was not registered, the group does not exist or the actor did not exist in this group.

***

#### <a name="RemoveFromPublicGroup"></a> RemoveFromPublicGroup() ####

`Bool Function RemoveFromPublicGroup(String asGroupName, Actor akNPC)`

Removes an actor from the specified public group.

**Argument:** `asGroupName`

The name of the group where the actor should be removed from.

**Argument:** `akNPC`

The actor we want to remove from the group.

**Return Value:** `Bool`

Returns True if the actor was removed from the group.

Returns False if the group does not exist or the actor did not exist in this group.

***

#### <a name="LinkPrivateGroupWithGV"></a> LinkPrivateGroupWithGV() ####

`Bool Function LinkPrivateGroupWithGV(Quest akToken, String asGroupName, GlobalVariable akGlobalVar, Int auiReturnType = 1)`

Links a global variable to the private group. The global variable can then be used e.g. in Condition Functions. Whenever the collective RP of the group changes, the GlobalVariable will also get updated to reflect this.

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

**Argument:** `asGroupName`

The name of the group that the global variable should be linked to.

**Argument:** `akGlobalVar`

The GlobalVariable that should be linked to to the group.

**Argument:** `auiReturnType`

The return can be 1, 2 or 3.

1 = updates the GlobalVariable with the highest RP an actor has in this group.
2 = updates the GlobalVariable with the lowest RP an actor has in this group.
3 = updates the GlobalVariable with the average RP of all actors in this group.

**Return Value:** `Bool`

Returns True if the actor was removed from the group.

Returns False if the group does not exist or the actor did not exist in this group.

***

#### <a name="LinkPublicGroupWithGV"></a> LinkPublicGroupWithGV() ####

`Bool Function LinkPublicGroupWithGV(String asGroupName, GlobalVariable akGlobalVar, Int auiReturnType = 1)`

#### <a name="ModPrivateGroupRP"></a> ModPrivateGroupRP() ####

`Bool Function ModPrivateGroupRP(Quest akToken, String asGroupName, Float afRelationshipPoints, Bool abIsSurplusCarryingOver = True)`

**Argument:** `akToken`

The quest object that registered with the relationship framework using RegisterForRelationshipModule().

***

#### <a name="ModPublicGroupRP"></a> ModPublicGroupRP() ####

`Bool Function ModPublicGroupRP(String asGroupName, Float afRelationshipPoints, Bool abIsSurplusCarryingOver = True)`

***

#### <a name="ModRelationshipPoints"></a> ModRelationshipPoints() ####

`Float Function ModRelationshipPoints(Actor akNPC, Float aiRelationshipPoints, Bool abIsSurplusCarryingOver = True)`

Modifies `akNPC`'s RP (short for relationship points) by a `aiRelationshipPoints` amount.

**Argument:** `akNPC`

The actor whose RP we want to modify.

**Argument:** `aiRelationshipPoints`

The amount of RP we want to add or remove. Positive float numbers will increase the actor's RP, negative numbers will reduce it.

**Argument:** `abIsSurplusCarryingOver`

_Default value:_ True

In case the amount of RP added to an actor makes him cross over to the next stage of the relationship, `abIsSurplusCarryingOver` decides what should be done with the rest of the RP given to it. If left to True, the rest of the RP will still be added to the actor, thus progressing it further into the new relationship stage. If changed to False, the actor will take as much RP as needed to cross to over to the next stage over only. The rest of the RP will be lost.

**Return value:** `Float`

If successfull, will return the new RP of the actor `akNPC`.

If unsuccessful, will return 0.0

***

#### <a name="SetRelationshipPoints"></a> SetRelationshipPoints() ####

`Bool Function SetRelationshipPoints(Actor akNPC, Float aiRelationshipPoints)`

Sets `akNPC`'s RP (short for relationship points) to the value given by `aiRelationshipPoints`.

**Argument:** `akNPC`

The actor whose RP we want to set.

**Argument:** `aiRelationshipPoints`

The amount of RP we want to set the RP to. It can be positive or negative.

**Return value:** `Bool``

True if the RP was set successfully.

False if there was an error, e.g. invalid arguments for `akNPC` or `aiRelationshipPoints` passed

***

#### <a name="GetRPForNextRank"></a> GetRPForNextRank() ####

`Float Function GetRPForNextRank(Actor akNPC)`

Returns the RP (short for Relationship Points) that the actor `akNPC` needs to reach the next relationship rank, i.e. to reach stage 2 if the actor is at stage 1.

**Argument:** `akNPC`

The actor whose RP we are interested in.

**Return value:** `Float`

A float number equal to the amount of RP required to reach the next rank.

***

#### <a name="GetRPForPreviousRank"></a> GetRPForPreviousRank() ####

`Float Function GetRPForPreviousRank(Actor akNPC)`

Returns the RP (short for Relationship Points) that the actor `akNPC` needs to reach the previous relationship rank, i.e. to reach stage 1 if the actor is at stage 2.

**Argument:** `akNPC`

The actor whose RP we are interested in.

**Return value:** `Float`

A float number equal to the amount of RP required to reach the previous rank.