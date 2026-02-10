# MouseEventArgs Class

> **Summary:** Provides data for the events of the Mouse class.


| | MouseEventArgs Class |
|---|---|

 
> **Summary:** Provides data for the events of the [Mouse](T_Ranorex_Mouse.md) class.
 Inheritance Hierarchy System Object 
 System EventArgs 
 System.Windows.Forms MouseEventArgs 
 Ranorex MouseEventArgs 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class MouseEventArgs : MouseEventArgsPublic Class MouseEventArgs
	Inherits MouseEventArgs
```

 
The MouseEventArgs type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Button](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs.button#System_Windows_Forms_MouseEventArgs_Button) | Gets which mouse button was pressed. (Inherited from [MouseEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs).) |
| | [Clicks](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs.clicks#System_Windows_Forms_MouseEventArgs_Clicks) | Gets the number of times the mouse button was pressed and released. (Inherited from [MouseEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs).) |
| | [Delta](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs.delta#System_Windows_Forms_MouseEventArgs_Delta) | Gets a signed count of the number of detents the mouse wheel has rotated, multiplied by the WHEEL_DELTA constant. A detent is one notch of the mouse wheel. (Inherited from [MouseEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs).) |
| | [Location](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs.location#System_Windows_Forms_MouseEventArgs_Location) | Gets the location of the mouse during the generating mouse event. (Inherited from [MouseEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs).) |
| | [Simulated](P_Ranorex_MouseEventArgs_Simulated.md) | Gets a value indicating whether the event has been simulated or issued because of a physical mouse action. |
| | [SuppressMouseAction](P_Ranorex_MouseEventArgs_SuppressMouseAction.md) | Gets or sets a value indicating whether this mouse event should be suppressed, i.e. not passed on to the system. |
| | [Time](P_Ranorex_MouseEventArgs_Time.md) | Gets the time the event was raised at. |
| | [X](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs.x#System_Windows_Forms_MouseEventArgs_X) | Gets the x-coordinate of the mouse during the generating mouse event. (Inherited from [MouseEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs).) |
| | [Y](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs.y#System_Windows_Forms_MouseEventArgs_Y) | Gets the y-coordinate of the mouse during the generating mouse event. (Inherited from [MouseEventArgs](https://docs.microsoft.com/dotnet/api/system.windows.forms.mouseeventargs).) |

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