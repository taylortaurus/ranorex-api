# Duration Class

> **Summary:** Represents a span of time.


| | Duration Class |
|---|---|

 
> **Summary:** Represents a span of time.
 Inheritance Hierarchy System Object 
 Ranorex Duration 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
[TypeConverterAttribute(typeof(DurationDurationConverter))]
public sealed class Duration : IFormattable, 
	IComparable<Duration>, IComparable, IEquatable<Duration><SerializableAttribute>
<TypeConverterAttribute(GetType(DurationDurationConverter))>
Public NotInheritable Class Duration
	Implements IFormattable, IComparable(Of Duration), 
	IComparable, IEquatable(Of Duration)
```

 
The Duration type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Duration ](M_Ranorex_Duration__ctor.md) | Constructs a new instance and initializes it with the value of [Zero](F_Ranorex_Duration_Zero.md). |
| | [Duration(Int32)](M_Ranorex_Duration__ctor_1.md) | Constructs a new instance and initializes it with the given number of milliseconds. |
| | [Duration(TimeSpan)](M_Ranorex_Duration__ctor_2.md) | Constructs a new instance and initializes it with the value of the given [TimeSpan](P_Ranorex_Duration_TimeSpan.md). |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Milliseconds](P_Ranorex_Duration_Milliseconds.md) | Gets the number of milliseconds this instance represents. |
| | [TimeSpan](P_Ranorex_Duration_TimeSpan.md) | Gets a [TimeSpan](P_Ranorex_Duration_TimeSpan.md) representation of this instance. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Compare](M_Ranorex_Duration_Compare.md) | Compares two Duration objects and returns an indication of their relative values. |
| | [CompareTo(Object)](M_Ranorex_Duration_CompareTo_1.md) | Compares the current duration with another object of the same type. |
| | [CompareTo(Duration)](M_Ranorex_Duration_CompareTo.md) | Compares the current duration with another duration object. |
| | [Copy](M_Ranorex_Duration_Copy.md) | Returns a copy of the specified duration. |
| | [Equals(Object)](M_Ranorex_Duration_Equals_1.md) | Returns true if the two objects are equal. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(Duration)](M_Ranorex_Duration_Equals.md) | Indicates whether the current Duration is equal to another Duration . |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [FromMilliseconds](M_Ranorex_Duration_FromMilliseconds.md) | Returns a new Duration instance initialized by the milliseconds value. |
| | [FromTimeSpan](M_Ranorex_Duration_FromTimeSpan.md) | Returns a new Duration instance initialized by the [TimeSpan](P_Ranorex_Duration_TimeSpan.md) value. |
| | [GetHashCode](M_Ranorex_Duration_GetHashCode.md) | Gets a hash code for this instance. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Duration_Parse.md) | Parses the given [String](https://docs.microsoft.com/dotnet/api/system.string) and returns a new Duration instance. |
| | [ToMilliseconds](M_Ranorex_Duration_ToMilliseconds.md) | Returns the number of milliseconds represented by the Duration instance. |
| | [ToString ](M_Ranorex_Duration_ToString.md) | Returns a string representation of this instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [ToString(String)](M_Ranorex_Duration_ToString_1.md) | Returns a string representation of this instance. |
| | [ToString(String, IFormatProvider)](M_Ranorex_Duration_ToString_2.md) | Returns a string representation of this instance. |
| | [ToTimeSpan](M_Ranorex_Duration_ToTimeSpan.md) | Returns a [TimeSpan](P_Ranorex_Duration_TimeSpan.md) value corresponding to the Duration instance. |
| | [TryParse](M_Ranorex_Duration_TryParse.md) | Tries parsing the given [String](https://docs.microsoft.com/dotnet/api/system.string) to a Duration instance. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Addition(Int32, Duration)](M_Ranorex_Duration_op_Addition_3.md) | Adds two values. |
| | [Addition(TimeSpan, Duration)](M_Ranorex_Duration_op_Addition_4.md) | Adds two values. |
| | [Addition(Duration, Duration)](M_Ranorex_Duration_op_Addition.md) | Adds two values. |
| | [Addition(Duration, Int32)](M_Ranorex_Duration_op_Addition_1.md) | Adds two values. |
| | [Addition(Duration, TimeSpan)](M_Ranorex_Duration_op_Addition_2.md) | Adds two values. |
| | [Equality](M_Ranorex_Duration_op_Equality.md) | Returns true if the two Duration instances are equal. |
| | [GreaterThan(Int32, Duration)](M_Ranorex_Duration_op_GreaterThan_3.md) | Returns whether left is greater than right . |
| | [GreaterThan(TimeSpan, Duration)](M_Ranorex_Duration_op_GreaterThan_4.md) | Returns whether left is greater than right . |
| | [GreaterThan(Duration, Duration)](M_Ranorex_Duration_op_GreaterThan.md) | Returns whether left is greater than right . |
| | [GreaterThan(Duration, Int32)](M_Ranorex_Duration_op_GreaterThan_1.md) | Returns whether left is greater than right . |
| | [GreaterThan(Duration, TimeSpan)](M_Ranorex_Duration_op_GreaterThan_2.md) | Returns whether left is greater than right . |
| | [GreaterThanOrEqual(Int32, Duration)](M_Ranorex_Duration_op_GreaterThanOrEqual_3.md) | Returns whether left is greater than or equal to right . |
| | [GreaterThanOrEqual(TimeSpan, Duration)](M_Ranorex_Duration_op_GreaterThanOrEqual_4.md) | Returns whether left is greater than or equal to right . |
| | [GreaterThanOrEqual(Duration, Duration)](M_Ranorex_Duration_op_GreaterThanOrEqual.md) | Returns whether left is greater than or equal to right . |
| | [GreaterThanOrEqual(Duration, Int32)](M_Ranorex_Duration_op_GreaterThanOrEqual_1.md) | Returns whether left is greater than or equal to right . |
| | [GreaterThanOrEqual(Duration, TimeSpan)](M_Ranorex_Duration_op_GreaterThanOrEqual_2.md) | Returns whether left is greater than or equal to right . |
| | [ (Int32 to Duration)](M_Ranorex_Duration_op_Implicit_2.md) | Returns a new Duration instance initialized by the milliseconds value. |
| | [ (TimeSpan to Duration)](M_Ranorex_Duration_op_Implicit_3.md) | Returns a new Duration instance initialized by the [TimeSpan](P_Ranorex_Duration_TimeSpan.md) value. |
| | [ (Duration to Int32)](M_Ranorex_Duration_op_Implicit.md) | Returns the number of milliseconds represented by the Duration instance. |
| | [ (Duration to TimeSpan)](M_Ranorex_Duration_op_Implicit_1.md) | Returns a [TimeSpan](P_Ranorex_Duration_TimeSpan.md) value corresponding to the Duration instance. |
| | [Inequality](M_Ranorex_Duration_op_Inequality.md) | Returns true if the two Duration instances are not equal. |
| | [LessThan(Int32, Duration)](M_Ranorex_Duration_op_LessThan_3.md) | Returns whether left is less than right . |
| | [LessThan(TimeSpan, Duration)](M_Ranorex_Duration_op_LessThan_4.md) | Returns whether left is less than right . |
| | [LessThan(Duration, Duration)](M_Ranorex_Duration_op_LessThan.md) | Returns whether left is less than right . |
| | [LessThan(Duration, Int32)](M_Ranorex_Duration_op_LessThan_1.md) | Returns whether left is less than right . |
| | [LessThan(Duration, TimeSpan)](M_Ranorex_Duration_op_LessThan_2.md) | Returns whether left is less than right . |
| | [LessThanOrEqual(Int32, Duration)](M_Ranorex_Duration_op_LessThanOrEqual_3.md) | Returns whether left is less than or equal to right . |
| | [LessThanOrEqual(TimeSpan, Duration)](M_Ranorex_Duration_op_LessThanOrEqual_4.md) | Returns whether left is less than or equal to right . |
| | [LessThanOrEqual(Duration, Duration)](M_Ranorex_Duration_op_LessThanOrEqual.md) | Returns whether left is less than or equal to right . |
| | [LessThanOrEqual(Duration, Int32)](M_Ranorex_Duration_op_LessThanOrEqual_1.md) | Returns whether left is less than or equal to right . |
| | [LessThanOrEqual(Duration, TimeSpan)](M_Ranorex_Duration_op_LessThanOrEqual_2.md) | Returns whether left is less than or equal to right . |
| | [Multiply](M_Ranorex_Duration_op_Multiply.md) | Multiplies a duration by the specified factor . |
| | [Subtraction(Int32, Duration)](M_Ranorex_Duration_op_Subtraction_3.md) | Subtracts two values. |
| | [Subtraction(TimeSpan, Duration)](M_Ranorex_Duration_op_Subtraction_4.md) | Subtracts two values. |
| | [Subtraction(Duration, Duration)](M_Ranorex_Duration_op_Subtraction.md) | Subtracts two values. |
| | [Subtraction(Duration, Int32)](M_Ranorex_Duration_op_Subtraction_1.md) | Subtracts two values. |
| | [Subtraction(Duration, TimeSpan)](M_Ranorex_Duration_op_Subtraction_2.md) | Subtracts two values. |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [MaxValue](F_Ranorex_Duration_MaxValue.md) | Represents the maximum Duration value. This field is read-only. |
| | [MinValue](F_Ranorex_Duration_MinValue.md) | Represents the minimum Duration value. This field is read-only. |
| | [Zero](F_Ranorex_Duration_Zero.md) | Represents the zero Duration value. This field is read-only. |

 Top Remarks This class facilitates creating objects that represent a span of time by providing initializers that take an Int32 (regarded as milliseconds) or a TimeSpan . See Also 
#### Reference
 Ranorex Namespace