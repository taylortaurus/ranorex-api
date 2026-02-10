# ElementSnapshot Class

> **Summary:** Represents the container for a tree of element snapshots.


| | ElementSnapshot Class |
|---|---|

 
> **Summary:** Represents the container for a tree of element snapshots.
 Inheritance Hierarchy System Object 
 Ranorex.Core ElementSnapshot 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ElementSnapshotPublic Class ElementSnapshot
```

 
The ElementSnapshot type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Config](P_Ranorex_Core_ElementSnapshot_Config.md) | Gets the configuration that was used to create the snapshot with. |
| | [Description](P_Ranorex_Core_ElementSnapshot_Description.md) | An optional description of the snapshot. |
| | [Element](P_Ranorex_Core_ElementSnapshot_Element.md) | The snapshotted element that the snapshot was created for, i.e. the returned snapshotted element corresponds to the element passed to the [Capture](https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.capture) method. |
| | [RootElement](P_Ranorex_Core_ElementSnapshot_RootElement.md) | The root element of the snapshotted element tree. |
| | [ScreenShot](P_Ranorex_Core_ElementSnapshot_ScreenShot.md) | A screenshot of the previously captured element. |
| | [TimeStamp](P_Ranorex_Core_ElementSnapshot_TimeStamp.md) | The timestamp when the snapshot was made. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Capture(Element, Boolean)](M_Ranorex_Core_ElementSnapshot_Capture.md) | Creates a new snapshot from a given (live) element instance. |
| | [Capture(Element, Boolean, Boolean)](M_Ranorex_Core_ElementSnapshot_Capture_1.md) | Creates a new snapshot from a given (live) element instance. |
| | [CreateFromFile](M_Ranorex_Core_ElementSnapshot_CreateFromFile.md) | Load a snapshot from a file and create an instance for it. |
| | [CreateSimpleClone(Element, Int32)](M_Ranorex_Core_ElementSnapshot_CreateSimpleClone.md) | Creates a simple clone snapshot of the element. |
| | [CreateSimpleClone(Element, Int32, Boolean)](M_Ranorex_Core_ElementSnapshot_CreateSimpleClone_1.md) | Creates a simple clone snapshot of the element. |
| | [DeserializeXml(XmlDoc)](M_Ranorex_Core_ElementSnapshot_DeserializeXml.md) | Creates a snapshot from an XML document. |
| | [DeserializeXml(String)](M_Ranorex_Core_ElementSnapshot_DeserializeXml_1.md) | Creates a snapshot from an XML document string. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [SaveToFile](M_Ranorex_Core_ElementSnapshot_SaveToFile.md) | Saves the snapshot to a file. |
| | [SerializeXml](M_Ranorex_Core_ElementSnapshot_SerializeXml.md) | Serializes the complete snapshot as an XML document string. |
| | [SerializeXmlDoc](M_Ranorex_Core_ElementSnapshot_SerializeXmlDoc.md) | Serializes the complete snapshot as an XML document. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace