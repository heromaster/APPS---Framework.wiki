To access the framework, create a quest and create a new script which subclasses APPS_ModRegFW_Functions and you are ready to go.

Example:

`ScriptName MyMod Extends APPS_ModRegFW_Functions`

In the property window you can set the name of your mod. Leave it empty, if you have named your quest already.

Solution 1:

![Name of mod by quest name](https://www.dropbox.com/s/rtb66cgchyelk30/Screenshot%202014-10-26%2016.07.09.png?dl=1)


Solution 2:

![Name of mod by quest name](https://www.dropbox.com/s/84ggyl87488rddl/Screenshot%202014-10-26%2015.59.51.png?dl=1)

***

[Function RegisterMod()](#RegisterMod)

[Function RegisterInitQuest()](#RegisterInitQuest)

Function RegisterUninstallQuest()

Function IsModRegistered()

***

<a name="RegisterMod"></a>`Bool Function RegisterMod()`

**Description:** Registers a mod to access advanced functions of the framework. The token is the quest form where this script is attached to. If you want to update the token, this function should be called again with a different Quest.

If the token is not valid anymore, your mod will be wiped from the framework and is not able anymore to access the functions of the framework.

**Return value:** Bool

Returns True if the mod is successfully registered, the token is updated or the token is already in the registration list.

Returns False if no name of the mod is delivered(No quest name or ModName property set).

***

<a name="RegisterInitQuest"></a>`Bool Function RegisterInstallQuest(Quest akInstallQuest = None, Int auiSetStage = 0)`

**Description:** Registers a quest to initialize your mod in a more safe and controlled way.

**Optional arguments: akInstallQuest**

_Default value:_ None

If no argument is passed this function assumes that the quest this script is attached should be used as to initialize your mod.

**Optional arguments: auiSetStage**

_Default value:_ 0

This argument tells the framework which stage the quest should be set to be initialized itself. If the quest is the same as the script which calls this function, you have to set a stage which is greater than 0.

If your init quest has no stages then use -1 to tell the framework that the quest has no stages.

If your init quest has stages then by passing a stage tells the framework which stage should be started (Usually the stage which is marked as Startup Stage in the Quest Stages tab).

***
