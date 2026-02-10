# GestureDirection Structure

> **Summary:** DataStucture to define a direction for gesture record items. The direction is defined clockwise starting with 0° which corresponds to the direction right.


| | GestureDirection Structure |
|---|---|

 
> **Summary:** DataStucture to define a direction for gesture record items. The direction is defined clockwise starting with 0° which corresponds to the direction right.
 Namespace: Ranorex.Core.Recorder.Touch 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public struct GestureDirection<SerializableAttribute>
Public Structure GestureDirection
```

 
The GestureDirection type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [GestureDirection](M_Ranorex_Core_Recorder_Touch_GestureDirection__ctor.md) | Initializes a new direction with the given angle. The angle can have values bigger than 360.0 and smaller than 0.0. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.valuetype.equals#System_ValueType_Equals_System_Object_) | Indicates whether this instance and a specified object are equal. (Inherited from [ValueType](https://docs.microsoft.com/dotnet/api/system.valuetype).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [FromDegrees](M_Ranorex_Core_Recorder_Touch_GestureDirection_FromDegrees.md) | Converts operator from double to direction. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#System_ValueType_GetHashCode) | Returns the hash code for this instance. (Inherited from [ValueType](https://docs.microsoft.com/dotnet/api/system.valuetype).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Recorder_Touch_GestureDirection_ToString.md) | Returns the string representation of the direction. For the four main directions the string representation will be: 'Right (0°)', 'Down (90°), 'Left (180°)' and 'Up (270°)'. For every other angle the representation will be 'Angle°' with at most one decimal place if a decimal place is required. (Overrides [ValueType ToString ](https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#System_ValueType_ToString).) |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [ (Double to GestureDirection)](M_Ranorex_Core_Recorder_Touch_GestureDirection_op_Implicit_1.md) | Implicit conversion operator from double to direction. |
| | [ (GestureDirection to Double)](M_Ranorex_Core_Recorder_Touch_GestureDirection_op_Implicit.md) | Implicit conversion operator from direction to double. |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [Angle](F_Ranorex_Core_Recorder_Touch_GestureDirection_Angle.md) | The angle of the direction in degrees. 0° is equal to the direction 'Right'. Direction is clockwise. |
| | [Down](F_Ranorex_Core_Recorder_Touch_GestureDirection_Down.md) | Static readonly direction defining the 'Down' direction (90°). |
| | [Left](F_Ranorex_Core_Recorder_Touch_GestureDirection_Left.md) | Static readonly direction defining the 'Left' direction (180°). |
| | [Right](F_Ranorex_Core_Recorder_Touch_GestureDirection_Right.md) | Static readonly direction defining the 'Right' direction (0°). |
| | [Up](F_Ranorex_Core_Recorder_Touch_GestureDirection_Up.md) | Static readonly direction defining the'Up' direction (270°). |

 Top See Also 
#### Reference
 Ranorex.Core.Recorder.Touch Namespace