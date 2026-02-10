# CapabilityNotSupportedException Class

> **Summary:** Exception that is thrown when an element does not provide a required capability.


| | CapabilityNotSupportedException Class |
|---|---|

 
> **Summary:** Exception that is thrown when an element does not provide a required capability.
 Inheritance Hierarchy System Object 
 System Exception 
 Ranorex RanorexException 
 Ranorex CapabilityNotSupportedException 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class CapabilityNotSupportedException : RanorexException<SerializableAttribute>
Public Class CapabilityNotSupportedException
	Inherits RanorexException
```

 
The CapabilityNotSupportedException type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [CapabilityNotSupportedException ](M_Ranorex_CapabilityNotSupportedException__ctor.md) | Creates a new instance. |
| | [CapabilityNotSupportedException(SerializationInfo, StreamingContext)](M_Ranorex_CapabilityNotSupportedException__ctor_1.md) | Creates a new instance. |
| | [CapabilityNotSupportedException(String, Element)](M_Ranorex_CapabilityNotSupportedException__ctor_2.md) | Creates a new instance. |
| | [CapabilityNotSupportedException(String, String, Element)](M_Ranorex_CapabilityNotSupportedException__ctor_3.md) | Creates a new instance. |
| | [CapabilityNotSupportedException(String, String, Element, Exception)](M_Ranorex_CapabilityNotSupportedException__ctor_4.md) | Creates a new instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [CapabilityName](P_Ranorex_CapabilityNotSupportedException_CapabilityName.md) | The name of the capability that is unsupported. |
| | [Data](https://docs.microsoft.com/dotnet/api/system.exception.data#System_Exception_Data) | Gets a collection of key/value pairs that provide additional user-defined information about the exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [Element](P_Ranorex_CapabilityNotSupportedException_Element.md) | The element that does not support the capability. |
| | [HelpLink](https://docs.microsoft.com/dotnet/api/system.exception.helplink#System_Exception_HelpLink) | Gets or sets a link to the help file associated with this exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [HResult](https://docs.microsoft.com/dotnet/api/system.exception.hresult#System_Exception_HResult) | Gets or sets HRESULT, a coded numerical value that is assigned to a specific exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [InnerException](https://docs.microsoft.com/dotnet/api/system.exception.innerexception#System_Exception_InnerException) | Gets the [Exception](https://docs.microsoft.com/dotnet/api/system.exception) instance that caused the current exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [Message](https://docs.microsoft.com/dotnet/api/system.exception.message#System_Exception_Message) | Gets a message that describes the current exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [MetaInfos](P_Ranorex_RanorexException_MetaInfos.md) | Gets or sets a dictionary containing report meta infos for this exception. (Inherited from [RanorexException](T_Ranorex_RanorexException.md).) |
| | [Source](https://docs.microsoft.com/dotnet/api/system.exception.source#System_Exception_Source) | Gets or sets the name of the application or the object that causes the error. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [StackTrace](https://docs.microsoft.com/dotnet/api/system.exception.stacktrace#System_Exception_StackTrace) | Gets a string representation of the immediate frames on the call stack. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [TargetSite](https://docs.microsoft.com/dotnet/api/system.exception.targetsite#System_Exception_TargetSite) | Gets the method that throws the current exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetBaseException](https://docs.microsoft.com/dotnet/api/system.exception.getbaseexception#System_Exception_GetBaseException) | When overridden in a derived class, returns the [Exception](https://docs.microsoft.com/dotnet/api/system.exception) that is the root cause of one or more subsequent exceptions. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetObjectData](M_Ranorex_CapabilityNotSupportedException_GetObjectData.md) | When overridden in a derived class, sets the [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with information about the exception. (Overrides [RanorexException GetObjectData(SerializationInfo, StreamingContext)](M_Ranorex_RanorexException_GetObjectData.md).) |
| | [GetReportMetadata](M_Ranorex_RanorexException_GetReportMetadata.md) | Gets the report metadata. (Inherited from [RanorexException](T_Ranorex_RanorexException.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.exception.gettype#System_Exception_GetType) | Gets the runtime type of the current instance. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [SetMetaInfos](M_Ranorex_RanorexException_SetMetaInfos.md) | Sets the report meta data for this exception instance. (Inherited from [RanorexException](T_Ranorex_RanorexException.md).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.exception.tostring#System_Exception_ToString) | Creates and returns a string representation of the current exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [SerializeObjectState](https://docs.microsoft.com/dotnet/api/system.exception.serializeobjectstate) | Occurs when an exception is serialized to create an exception state object that contains serialized data about the exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |

 Top See Also 
#### Reference
 Ranorex Namespace