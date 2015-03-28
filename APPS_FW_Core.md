#### GetBaseAPI() ####

`APPS_FW_Registrar Function GetBaseAPI()`

With this function call you can get the base API of the registrar script. This function is useful if you need the API on scripts or script fragments which are not extending a Quest Form (In a ReferenceAlias script for example).

You also could use this call to check if the APPS - Framework is installed, but be aware that checking it this way it will throw a warning in the Papyrus.log.

**Return value:** `APPS_FW_Registrar`

Returns the Quest Form of the Registrar API.

**Example:**

    ScriptName MyAlias Extends ReferenceAlias

    Event OnInit()
        If(GetOwningQuest().IsRunning)
            APPS_FW_Registrar Registrar = APPS_FW_Core.GetBaseAPI()

            If(Registrar)
                If(Registrar.IsModRegistered("MyMod"))
                    ;Do your stuff
                EndIf
            EndIf
        EndIf
     EndEvent

***

#### IsModRegistered() ####

`Bool Function IsModRegistered(String asModName)`

Here you can check if a specific mod is registered with the framework. This function is available in every submodule of the framework.

**Argument:** `asModName`

The name of the mod you are looking for.

**Return value:** `Bool`

True if the mod has been found.

False if the mod has not been found.

**Example:**

    ScriptName MyMod Extends APPS_FW_Registrar

    Function Fragment_0()
        RegisterMod()

        If(!IsModRegistered("AnotherMod"))
            RegisterForRelationshipModule()
        EndIf
    EndFunction

***