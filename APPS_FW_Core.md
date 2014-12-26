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

    Event OnInit()
        RegisterMod()

        If(!IsModRegistered("AnotherMod"))
            RegisterForRelationshipModule()
        EndIf
    EndEvent

***