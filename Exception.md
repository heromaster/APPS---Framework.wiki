[Function Notify()](#Notify)

[Function Warn()](#Warn)

[Function Throw()](#Throw)

***

`Function Notify(String asModName, String asMessage, Bool abDisplayOnScreen = True, Bool abAsNotification = True)`

**Description:**
This function notifies the user.

**Argument: asModName**

The name of your mod you registered with the framework.

**Argument: asMessage**

The message you want to display to the user. The notifications are being logged if you have set it up.

**Optional argument: abDisplayOnScreen**

_Default value:_ True

If you just want to log your notifications, set this argument to False.

**Optional argument: abAsNotification**

_Default value:_ True

Your notifications will be displayed in the upper left corner if this argument is set to True else they will be displayed as a MessageBox.

Note: If argument abDisplayOnScreen is set to False this argument will be ignored.

**Example**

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