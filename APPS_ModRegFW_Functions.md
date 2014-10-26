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

Function RegisterInitQuest()

Function RegisterUninstallQuest()

Function IsModRegistered()

***

<a name="RegisterMod"></a>`Bool Function RegisterMod()`
Registers a mod to access advanced functions of the framework.												|
   |If a mod wants to update its token, this function should be called again with a different Quest.			|
   |------------------------------------------------------------------------------------------------------------|																		|
   |Return value: Bool																							|
   |Returns True if the mod is successfully registered, the token is updated or the token is already in the		|
   |registration list.																							|
   |Returns False if no name of the mod is delivered(No quest full name or ModName property set)				|
   |------------------------------------------------------------------------------------------------------------| /;