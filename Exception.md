[Function Notify()](#Notify)

[Function Warn()](#Warn)

[Function Throw()](#Throw)

***

<a name="Notify"></a>`Function Notify(String asModName, String asMessage, Bool abDisplayOnScreen = True, Bool abAsNotification = True)`

**Description:** This function sends notification messages to the user.

**Argument: asModName**

The name of your mod you registered with the framework.

**Argument: asMessage**

The message you want to display to the user. The notifications are being logged if you have set it up via the [SetInfoHandling()](https://github.com/heromaster/APPS---Framework/wiki/APPS_FW_Registrar#SetInfoHandling) function.

**Optional argument: abDisplayOnScreen**

_Default value:_ True

If you do not want to let this message shown to the user you can set this argument to False. The notification will still be logged to file if you have set it up in the SetInfoHandling() function (Or the user has set it up in the MCM menu).

_Note:_ If abDisplayInfos in the SetInfoHandler function is set to False this setting will be ignored.
Your notifications will be displayed in the upper left corner if this argument is set to True else they will be displayed as a MessageBox.

**Optional argument: abAsNotification**

_Default value:_ True

If this argument is True then this notification will be shown in the upper left corner and fade away after a specific amount of time. It is the same behavior as if you would have send a Debug.Notification().

If it is set to False your notification will be displayed as a MessageBox instead where the user has to click the OK button to continue the game.
 
_Note:_ If argument abDisplayOnScreen is set to False this argument will be ignored.

**Example**

     Exception.Notify("YourMod", "The answer is 42, ser!", False)
***

<a name="Warn"></a>`Function Warn(String asModName, String asMessage, String asReason = "", Bool abAsNotification = False)`

**Description:**

**Optional argument: abLogErrors**

_Default value:_ True

**Optional argument: abDisplayErrors**

_Default value:_ True

**Example**

***

<a name="Throw"></a>`Function Throw(String asModName, String asMessage, String asReason)`

**Description:**

**Optional argument: abLogErrors**

_Default value:_ True

**Optional argument: abDisplayErrors**

_Default value:_ True

**Example**

***