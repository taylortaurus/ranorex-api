# Distance Structure

> **Summary:** Represents an proportional or fixed distance in pixels.


| | Distance Structure |
|---|---|

 
> **Summary:** Represents an proportional or fixed distance in pixels.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[TypeConverterAttribute(typeof(DistanceDistanceConverter))]
public struct Distance<TypeConverterAttribute(GetType(DistanceDistanceConverter))>
Public Structure Distance
```

 
The Distance type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Distance(Double)](M_Ranorex_Core_Distance__ctor.md) | Creates a new proportional distance. |
| | [Distance(Int32)](M_Ranorex_Core_Distance__ctor_1.md) | Creates a new fixed distance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [FixedDistance](P_Ranorex_Core_Distance_FixedDistance.md) | Gets the fixed distance in pixels. Throws an exception if the distance is a proportional distance. |
| | [IsFixedDistance](P_Ranorex_Core_Distance_IsFixedDistance.md) | Gets a value indicating whether the this instance is a fixed e.g. has a fixed pixel value. |
| | [ProportionalDistance](P_Ranorex_Core_Distance_ProportionalDistance.md) | Gets the proportional distance. Throws an exception if the distance is a fixed distance. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CalculateFixedDistance](M_Ranorex_Core_Distance_CalculateFixedDistance.md) | Calculates the fixed distance for the specified element rectangle and the given angle. |
| | [Equals](M_Ranorex_Core_Distance_Equals.md) | Compares two distances if they are equal. (Overrides [ValueType Equals(Object)](https://docs.microsoft.com/dotnet/api/system.valuetype.equals#System_ValueType_Equals_System_Object_).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [FromFixedDistance](M_Ranorex_Core_Distance_FromFixedDistance.md) | Converts from [Int32](https://docs.microsoft.com/dotnet/api/system.int32) to a Distance . |
| | [FromProportionalDistance](M_Ranorex_Core_Distance_FromProportionalDistance.md) | Converts from [Double](https://docs.microsoft.com/dotnet/api/system.double) to a Distance . |
| | [GetHashCode](M_Ranorex_Core_Distance_GetHashCode.md) | Returns a integer hash code for the current object. (Overrides [ValueType GetHashCode ](https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#System_ValueType_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Core_Distance_Parse.md) | Converts a string representation of a distance to its distance equivalent. |
| | [ToString](M_Ranorex_Core_Distance_ToString.md) | Returns a string representation of the distance. (Overrides [ValueType ToString ](https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#System_ValueType_ToString).) |
| | [TryParse](M_Ranorex_Core_Distance_TryParse.md) | Converts a string representation of a distance to its distance equivalent. The return value indicates whether the conversion succeeded. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_Core_Distance_op_Equality.md) | Compares two distances if they are equal. |
| | [ (Double to Distance)](M_Ranorex_Core_Distance_op_Implicit.md) | Performs an implicit conversion from [Double](https://docs.microsoft.com/dotnet/api/system.double) to a Distance . |
| | [ (Int32 to Distance)](M_Ranorex_Core_Distance_op_Implicit_1.md) | Performs an implicit conversion from [Int32](https://docs.microsoft.com/dotnet/api/system.int32) to a Distance . |
| | [Inequality](M_Ranorex_Core_Distance_op_Inequality.md) | Compares two distances if they are not equal. |

 Top Remarks A fixed distance specifies the distance in pixels. The proportional distance is specified as the percentage of an elements width or height. Proportional distances are only useful when they are used in conjunction with an GestureDirection to calculate the fixed distance based on some element rectangle. See Also 
#### Reference
 Ranorex.Core Namespace