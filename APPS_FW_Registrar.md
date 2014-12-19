To access the framework, create a quest and create a new script which subclasses APPS_ModRegFW_Functions and you are ready to go.

Example:

`ScriptName MyMod Extends APPS_FW_Registrar`

In the property window you can set the name of your mod. Leave it empty, if you have named your quest already.

Solution 1:

![Name of mod by quest name](https://www.dropbox.com/s/rtb66cgchyelk30/Screenshot%202014-10-26%2016.07.09.png?dl=1)


Solution 2:

![Name of mod by quest name](https://www.dropbox.com/s/84ggyl87488rddl/Screenshot%202014-10-26%2015.59.51.png?dl=1)

***
### Registration functions ###

[RegisterMod()](#RegisterMod)

[RegisterInitQuest()](#RegisterInitQuest)

[RegisterUninstallQuest()](#RegisterUninstallQuest)

[RegisterForExceptionModule()](#RegisterForExceptionModule)

[RegisterForRelationshipModule()](#RegisterForRelationshipModule)

### Exception module functions ###

[SetInfoHandling()](#SetInfoHandling)

[SetWarningHandling()](#SetWarningHandling)

[SetErrorHandling()](#SetErrorHandling)

***

## Function descriptions ##

#### <a name="RegisterMod"> </a>RegisterMod() ####

`Bool Function RegisterMod()`

**Description:** Registers a mod to access advanced functions of the framework. The token is the quest form where this script is attached to. If you want to update the token, this function should be called again with a different Quest.

If the token is not valid anymore, your mod will be wiped from the framework and will not be able to access the functions of the framework anymore.

**Return value:** Bool

Returns True if the mod is successfully registered, the token is updated or the token is already in the registration list.

Returns False if no mod name is delivered (no quest name or ModName property set).

***

#### <a name="RegisterInitQuest"></a>RegisterInitQuest() ####

`Bool Function RegisterInitQuest(Quest akInstallQuest = None, Int aiSetStage = 0)`

**Description:** Registers a quest to initialize your mod in a more safe and controlled way.

**Optional argument: akInstallQuest**

_Default value:_ None

If no argument is passed this function assumes that the quest this script is attached should be used to initialize your mod.

**Optional argument: aiSetStage**

_Default value:_ 0

This argument tells the framework which stage the quest should be set to, in order to be initialized. If the quest is the same as the script which calls this function, you have to set a stage which is greater than 0.

If your init quest has stages, then supplying a stage tells the framework which stage should be started (Usually the stage which is marked as Startup Stage in the Quest Stages tab).

**Example**

    ScriptName MyMod Extends APPS_FW_Registrar
    Quest Property MyInitQuest Auto

    Event OnInit()
        ;Exit the event if the quest is not running (OnInit() will be fired twice if the quest has no 'Run Once' flag)
        If(!Self.IsRunning())
            Return
        EndIf

        RegisterMod()
        RegisterInitQuest(MyInitQuest)
    EndEvent

***

#### <a name="RegisterUninstallQuest"></a>RegisterUninstallQuest() ####

`Bool Function RegisterUninstallQuest(Quest akUninstallQuest = None, Int aiSetStage = 0)`

**Description:** Registers a quest for uninstalling your mod.

**Optional argument: akUninstallQuest**

_Default value:_ None

If no argument is passed this function assumes that the quest this script is attached should be used to uninstall your mod.

**Optional argument: aiSetStage**

_Default value:_ 0

This argument tells the framework which stage the quest should be set to, in order to start uninstalling. If the quest is the same as the script which calls this function, you have to set a stage which is greater than 0. If your quest also handles the initialization this stage must another stage than used for the initialization.

If your uninstall quest has stages, then supplying a stage tells the framework which stage should be started (Usually the stage which is marked as Startup Stage in the Quest Stages tab).

**Example**

    ScriptName MyMod Extends APPS_FW_Registrar
    Quest Property MyInitQuest Auto
    Quest Property MyUninstallQuest Auto

    Event OnInit()
        ;Exit the event if the quest is not running (OnInit() will be fired twice if the quest has no 'Run Once' flag)
        If(!Self.IsRunning())
            Return
        EndIf

        RegisterMod()
        RegisterInitQuest(MyInitQuest)
        RegisterUninstallQuest(MyUninstallQuest)
    EndEvent

***

#### <a name="RegisterForExceptionModule"></a>RegisterForExceptionModule() ####

`Function RegisterForExceptionModule(String asLogName)`

**Description:** Registers your mod with the exception module. Although you can use the exception module without registering to it, it is recommended to do so if you want to provide your informations in your own log file. Without registering, your informations are stored in the APPS_Framework.log file by default.

**Argument: asLogName**

Provide a log name for your mod. The log name may only contain letters, numbers and the underscore '_' special char.

**Example**

    ScriptName MyMod Extends APPS_FW_Registrar

    Event OnInit()
        RegisterMod()
        RegisterForExceptionModule("MyMod_Log")
    EndEvent

***

#### <a name="RegisterForRelationshipModule"></a>RegisterForRelationshipModule() ####

`Function RegisterForRelationshipModule()`

**Description:** Registers your mod with the relationship part of the module. You can use the relationship module without registering to the framework. If you want to access the more advanced features of the relationship module you have to be registered.

**Example**

    ScriptName MyMod Extends APPS_FW_Registrar

    Event OnInit()
        RegisterMod()
        RegisterForRelationshipModule()
    EndEvent

***

<a name="SetInfoHandling"></a>`Function SetInfoHandling(Bool abLogInfos = True, Bool abDisplayInfos = True)`

**Description:** Sets how information should be provided through the framework. This is the setup for the [Notify()](https://github.com/heromaster/APPS---Framework/wiki/Exception#Notify) function in the Exception script.

_Note:_ Those settings can be changed by the user in the MCM menu.

**Optional argument: abLogInfos**

_Default value:_ True

Set this argument to False if you do not want to log your informations to file.

**Optional argument: abDisplayInfos**

_Default value:_ True

Set this argument to False if you do not want to display informations to the screen.

**Example**

    ScriptName MyMode Extends APPS_FW_Registrar

    Event OnInit()
        RegisterMod()
        RegisterForExceptionModule()
        SetInfoHandling(True, False)
    EndEvent

***

#### <a name="SetWarningHandling"></a>SetWarningHandling() ####

`Function SetWarningHandling(Bool abLogWarnings = True, Bool abDisplayWarnings = True)`


**Description:** Sets how information should be provided through the framework. This is the setup for the [Warn()](https://github.com/heromaster/APPS---Framework/wiki/Exception#Warn) function in the Exception script.

_Note:_ Those settings can be changed by the user in the MCM menu.

**Optional argument: abLogWarnings**

_Default value:_ True

Set this argument to False if you do not want to log your warnings to file.

**Optional argument: abDisplayWarnings**

_Default value:_ True

Set this argument to False if you do not want to display warnings to the screen.

**Example**

    ScriptName MyMode Extends APPS_FW_Registrar

    Event OnInit()
        RegisterMod()
        RegisterForExceptionModule()
        SetWarningHandling(True, False)
    EndEvent

***

<a name="SetErrorHandling"></a>`Function SetErrorHandling(Bool abLogErrors = True, Bool abDisplayErrors = True)`

**Description:** Sets how information should be provided through the framework. This is the setup for the [Throw()](https://github.com/heromaster/APPS---Framework/wiki/Exception#Throw) function in the Exception script.

_Note:_ Those settings can be changed by the user in the MCM menu.

**Optional argument: abLogErrors**

_Default value:_ True

Set this argument to False if you do not want to log your errors to file.

**Optional argument: abDisplayErrors**

_Default value:_ True

Set this argument to False if you do not want to display warnings to the screen.

**Example**

    ScriptName MyMode Extends APPS_FW_Registrar

    Event OnInit()
        RegisterMod()
        RegisterForExceptionModule()
        SetErrorHandling(True, False)
    EndEvent

***