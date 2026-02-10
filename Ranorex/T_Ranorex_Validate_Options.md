# Validate.Options Class

> **Summary:** Provides additional options for a validation action.


| | ValidateOptions Class |
|---|---|

 
> **Summary:** Provides additional options for a validation action.
 Inheritance Hierarchy System Object 
 Ranorex Validate Options 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class Options : IEquatable<ValidateOptions>Public NotInheritable Class Options
	Implements IEquatable(Of ValidateOptions)
```

 
The Validate Options type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Validate Options ](M_Ranorex_Validate_Options__ctor.md) | Initializes a new instance of the Validate Options class with default values. |
| | [Validate Options(Boolean)](M_Ranorex_Validate_Options__ctor_4.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(ReportLevel)](M_Ranorex_Validate_Options__ctor_1.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(Validate ResultOption)](M_Ranorex_Validate_Options__ctor_3.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(Boolean, ReportLevel)](M_Ranorex_Validate_Options__ctor_5.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(Boolean, Validate ResultOption)](M_Ranorex_Validate_Options__ctor_9.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(ReportLevel, Validate ResultOption)](M_Ranorex_Validate_Options__ctor_2.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(Boolean, ReportLevel, Validate ResultOption)](M_Ranorex_Validate_Options__ctor_8.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(Boolean, ReportLevel, ReportLevel, Validate ResultOption)](M_Ranorex_Validate_Options__ctor_6.md) | Initializes a new instance of the Validate Options class. |
| | [Validate Options(Boolean, ReportLevel, ReportLevel, Validate ResultOption, Validate ResultOption, Validate ResultOption, Validate ResultOption, Duration)](M_Ranorex_Validate_Options__ctor_7.md) | Initializes a new instance of the Validate Options class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Default](P_Ranorex_Validate_Options_Default.md) | Gets or set the default options for validation actions. |
| | [ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) | Gets or sets a value indicating whether an exception should be thrown if the validation fails. |
| | [GracePeriod](P_Ranorex_Validate_Options_GracePeriod.md) | Gets or sets the grace period allowed for attribute validations to stabilize before the validation fails. |
| | [ReportDifferenceImages](P_Ranorex_Validate_Options_ReportDifferenceImages.md) | Gets or sets a value specifying whether to add difference images to the report for image comparisons. |
| | [ReportExpectedAndActualImages](P_Ranorex_Validate_Options_ReportExpectedAndActualImages.md) | Gets or sets a value specifying whether to add the expected and actual images to the report for image validations. |
| | [ReportLevelOnFailure](P_Ranorex_Validate_Options_ReportLevelOnFailure.md) | Gets or sets the report level used if the validation fails. |
| | [ReportLevelOnSuccess](P_Ranorex_Validate_Options_ReportLevelOnSuccess.md) | Gets or sets the report level used if the validation succeeds. |
| | [ReportScreenshot](P_Ranorex_Validate_Options_ReportScreenshot.md) | Gets or sets a value specifying whether to add a screenshot to the report. |
| | [ReportSimilarity](P_Ranorex_Validate_Options_ReportSimilarity.md) | Gets or sets a value specifying whether to add the effective image similarity to the report. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals(Object)](M_Ranorex_Validate_Options_Equals_2.md) | Determines whether this instance is equal to obj . (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(Validate Options)](M_Ranorex_Validate_Options_Equals.md) | Indicates whether the current object is equal to another object of the same type. |
| | [Equals(Validate Options, Validate Options)](M_Ranorex_Validate_Options_Equals_1.md) | Returns true if the two instances are equal. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Validate_Options_GetHashCode.md) | Returns a static, very poor performing hash code! (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Validate_Options_Parse.md) | Parses the given [String](https://docs.microsoft.com/dotnet/api/system.string) and returns a new Validate Options instance. |
| | [ToString](M_Ranorex_Validate_Options_ToString.md) | Returns a string representation of the instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [TryParse](M_Ranorex_Validate_Options_TryParse.md) | Tries parsing the given [String](https://docs.microsoft.com/dotnet/api/system.string) to a Validate Options instance. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_Validate_Options_op_Equality.md) | Implements the operator ==. |
| | [Inequality](M_Ranorex_Validate_Options_op_Inequality.md) | Implements the operator !=. |

 Top See Also 
#### Reference
 Ranorex Namespace