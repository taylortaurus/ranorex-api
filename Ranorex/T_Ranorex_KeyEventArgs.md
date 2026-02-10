# KeyEventArgs Class

> **Summary:** Provides data for the events of the Keyboard class.


| | KeyEventArgs Class |
|---|---|

 
> **Summary:** Provides data for the events of the [Keyboard](T_Ranorex_Keyboard.md) class.
 Inheritance Hierarchy System Object 
 System EventArgs 
 System.Windows.Forms KeyEventArgs 
 Ranorex KeyEventArgs 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class KeyEventArgs : KeyEventArgsPublic Class KeyEventArgs
	Inherits KeyEventArgs
```

 
The KeyEventArgs type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Alt](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.alt#System_Windows_Forms_KeyEventArgs_Alt) | Gets a value indicating whether the ALT key was pressed. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [Control](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.control#System_Windows_Forms_KeyEventArgs_Control) | Gets a value indicating whether the CTRL key was pressed. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [Handled](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.handled#System_Windows_Forms_KeyEventArgs_Handled) | Gets or sets a value indicating whether the event was handled. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [KeyCode](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.keycode#System_Windows_Forms_KeyEventArgs_KeyCode) | Gets the keyboard code for a [KeyDown](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keydown) or [KeyUp](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keyup) event. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [KeyData](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.keydata#System_Windows_Forms_KeyEventArgs_KeyData) | Gets the key data for a [KeyDown](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keydown) or [KeyUp](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keyup) event. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [KeyValue](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.keyvalue#System_Windows_Forms_KeyEventArgs_KeyValue) | Gets the keyboard value for a [KeyDown](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keydown) or [KeyUp](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keyup) event. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [Modifiers](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.modifiers#System_Windows_Forms_KeyEventArgs_Modifiers) | Gets the modifier flags for a [KeyDown](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keydown) or [KeyUp](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.keyup) event. The flags indicate which combination of CTRL, SHIFT, and ALT keys was pressed. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [ScanCode](P_Ranorex_KeyEventArgs_ScanCode.md) | Gets the hardware scan code of the key that raised this event. |
| | [Shift](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.shift#System_Windows_Forms_KeyEventArgs_Shift) | Gets a value indicating whether the SHIFT key was pressed. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [Simulated](P_Ranorex_KeyEventArgs_Simulated.md) | Gets a value indicating whether the event has been simulated or issued because of a physical keyboard action. |
| | [SuppressKeyPress](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs.suppresskeypress#System_Windows_Forms_KeyEventArgs_SuppressKeyPress) | Gets or sets a value indicating whether the key event should be passed on to the underlying control. (Inherited from [KeyEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.keyeventargs).) |
| | [Time](P_Ranorex_KeyEventArgs_Time.md) | Gets the time the event was raised at. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex Namespace