# RxAggregateException Class

> **Summary:** Represents one or more errors that occur during application execution.


| | RxAggregateException Class |
|---|---|

 
> **Summary:** Represents one or more errors that occur during application execution.
 Inheritance Hierarchy System Object 
 System Exception 
 Ranorex RanorexException 
 Ranorex RxAggregateException 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class RxAggregateException : RanorexException<SerializableAttribute>
Public Class RxAggregateException
	Inherits RanorexException
```

 
The RxAggregateException type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [RxAggregateException ](M_Ranorex_RxAggregateException__ctor.md) | Initializes a new instance of the RxAggregateException class. |
| | [RxAggregateException(IEnumerable Exception )](M_Ranorex_RxAggregateException__ctor_1.md) | Initializes a new instance of the RxAggregateException class with references to the inner exceptions that are the cause of this exception. |
| | [RxAggregateException( Exception )](M_Ranorex_RxAggregateException__ctor_2.md) | Initializes a new instance of the RxAggregateException class with references to the inner exceptions that are the cause of this exception. |
| | [RxAggregateException(String)](M_Ranorex_RxAggregateException__ctor_4.md) | Initializes a new instance of the RxAggregateException class with a specified error message. |
| | [RxAggregateException(SerializationInfo, StreamingContext)](M_Ranorex_RxAggregateException__ctor_3.md) | Initializes a new instance of the RxAggregateException class with serialized data. |
| | [RxAggregateException(String, IEnumerable Exception )](M_Ranorex_RxAggregateException__ctor_5.md) | Initializes a new instance of the RxAggregateException class with a specified error message and references to the inner exceptions that are the cause of this exception. |
| | [RxAggregateException(String, Exception)](M_Ranorex_RxAggregateException__ctor_6.md) | Initializes a new instance of the RxAggregateException class with a specified error message and a reference to the inner exception that is the cause of this exception. |
| | [RxAggregateException(String, Exception )](M_Ranorex_RxAggregateException__ctor_7.md) | Initializes a new instance of the RxAggregateException class with a specified error message and references to the inner exceptions that are the cause of this exception. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Data](https://docs.microsoft.com/dotnet/api/system.exception.data#System_Exception_Data) | Gets a collection of key/value pairs that provide additional user-defined information about the exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [HelpLink](https://docs.microsoft.com/dotnet/api/system.exception.helplink#System_Exception_HelpLink) | Gets or sets a link to the help file associated with this exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [HResult](https://docs.microsoft.com/dotnet/api/system.exception.hresult#System_Exception_HResult) | Gets or sets HRESULT, a coded numerical value that is assigned to a specific exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [InnerException](https://docs.microsoft.com/dotnet/api/system.exception.innerexception#System_Exception_InnerException) | Gets the [Exception](https://docs.microsoft.com/dotnet/api/system.exception) instance that caused the current exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [InnerExceptions](P_Ranorex_RxAggregateException_InnerExceptions.md) | Gets a read-only collection of the [Exception](https://docs.microsoft.com/dotnet/api/system.exception) instances that caused the current exception. |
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
| | [Flatten](M_Ranorex_RxAggregateException_Flatten.md) | Flattens an RxAggregateException instances into a single, new instance. |
| | [GetBaseException](M_Ranorex_RxAggregateException_GetBaseException.md) | Returns the RxAggregateException that is the root cause of this exception. (Overrides [Exception GetBaseException ](https://docs.microsoft.com/dotnet/api/system.exception.getbaseexception#System_Exception_GetBaseException).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetObjectData](M_Ranorex_RxAggregateException_GetObjectData.md) | Sets the [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with information about the exception. (Overrides [RanorexException GetObjectData(SerializationInfo, StreamingContext)](M_Ranorex_RanorexException_GetObjectData.md).) |
| | [GetReportMetadata](M_Ranorex_RanorexException_GetReportMetadata.md) | Gets the report metadata. (Inherited from [RanorexException](T_Ranorex_RanorexException.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.exception.gettype#System_Exception_GetType) | Gets the runtime type of the current instance. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |
| | [Handle](M_Ranorex_RxAggregateException_Handle.md) | Invokes a handler on each [Exception](https://docs.microsoft.com/dotnet/api/system.exception) contained by this RxAggregateException . |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [SetMetaInfos](M_Ranorex_RanorexException_SetMetaInfos.md) | Sets the report meta data for this exception instance. (Inherited from [RanorexException](T_Ranorex_RanorexException.md).) |
| | [ToString](M_Ranorex_RxAggregateException_ToString.md) | Creates and returns a string representation of the current RxAggregateException . (Overrides [Exception ToString ](https://docs.microsoft.com/dotnet/api/system.exception.tostring#System_Exception_ToString).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [SerializeObjectState](https://docs.microsoft.com/dotnet/api/system.exception.serializeobjectstate) | Occurs when an exception is serialized to create an exception state object that contains serialized data about the exception. (Inherited from [Exception](https://docs.microsoft.com/dotnet/api/system.exception).) |

 Top Remarks RxAggregateException is used to consolidate multiple failures into a single, throwable exception object. See Also 
#### Reference
 Ranorex Namespace