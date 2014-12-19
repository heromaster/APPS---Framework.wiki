[Notify()](#Notify)

[Warn()](#Warn)

[Throw()](#Throw)

***

#### <a name="Notify"></a>Notify() ####

`Function Notify(String asModName, String asMessage, Bool abDisplayOnScreen = True, Bool abAsNotification = True)`

This function sends notification messages to the user.

**Argument:** `asModName`

The name of your mod you registered with the framework.

**Argument:** `asMessage`

The message you want to display to the user. The notifications are being logged if you have set it up via the [SetInfoHandling()](https://github.com/heromaster/APPS---Framework/wiki/APPS_FW_Registrar#SetInfoHandling) function.

**Optional argument:** `abDisplayOnScreen`

_Default value:_ True

If you do not want to let this message shown to the user you can set this argument to False. The notification will still be logged to file if you have set it up in the SetInfoHandling() function (Or the user has set it up in the MCM menu).

_Note:_ If `abDisplayInfos` in the SetInfoHandling() function is set to False this setting will be ignored.
Your notifications will be displayed in the upper left corner if this argument is set to True else it will be displayed as a MessageBox.

**Optional argument:** `abAsNotification`

_Default value:_ True

If this argument is True then this notification will be shown in the upper left corner and fade away after a specific amount of time. It is the same behavior as if you would have send a Debug.Notification().

If it is set to False your notification will be displayed as a MessageBox instead where the user has to click the OK button to continue the game.
 
_Note:_ If argument `abDisplayOnScreen` is set to False this argument will be ignored.

**Example**

`Exception.Notify("YourMod", "Ser, the answer is 42!", False)`

***

#### <a name="Warn"></a>Warn() ####

`Function Warn(String asModName, String asMessage, String asReason = "", Bool abAsNotification = False)`

This function sends warning messages to the user.

**Argument:** `asModName`

The name of your mod you registered with the framework.

**Argument:** `asMessage`

The message you want to display to the user. The warnings are being logged if you have set it up via the [SetWarningHandling()](https://github.com/heromaster/APPS---Framework/wiki/APPS_FW_Registrar#SetWarningHandling) function.

**Optional argument:** `asReason`

_Default value:_ ""

Optionally you can send a reason to be more specific about the warning you are sending.

**Optional argument:** `abAsNotification`

_Default value:_ False

If you set this argument to True the warning will be displayed as a notification in the upper left corner of the screen and fade away after a specific amount of time. It is the same behavior as if you would have send a Debug.Notification().

Otherwise the message will be displayed as MessageBox where the user has to click OK to continue the game.

_Note:_ If `abDisplayWarnings` in the SetWarningHandling() function is set to False this setting will be ignored.
Your notifications will be displayed in the upper left corner if this argument is set to True else it will be displayed as a MessageBox.

**Example**

`Exception.Warn("MyMod", "Something went wrong but we can fix that", "Invalid argument submitted")`

***

#### <a name="Throw"></a>Throw() ####

`Function Throw(String asModName, String asMessage, String asReason)`

This function sends error messages to the user.

**Argument:** `asModName`

The name of your mod you registered with the framework.

**Argument:** `asMessage`

The message you want to display to the user. The errors are being logged if you have set it up via the [SetErrorHandling()](https://github.com/heromaster/APPS---Framework/wiki/APPS_FW_Registrar#SetErrorHandling) function.

**Argument:** `asReason`

The reason what caused the error.

**Example**

`Exception.Throw("MyMod", "Something went terrible wrong!", "Invalid argument submitted")`
***