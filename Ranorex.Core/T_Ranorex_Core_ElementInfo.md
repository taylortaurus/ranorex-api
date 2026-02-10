# ElementInfo Class

> **Summary:** Represents a container for a single captured element and some additional information.


| | ElementInfo Class |
|---|---|

 
> **Summary:** Represents a container for a single captured element and some additional information.
 Inheritance Hierarchy System Object 
 Ranorex.Core ElementInfo 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class ElementInfo<SerializableAttribute>
Public Class ElementInfo
```

 
The ElementInfo type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [ElementInfo(Element, RxPath, Image, String, Guid)](M_Ranorex_Core_ElementInfo__ctor_1.md) | Initializes a new instance of the ElementInfo class. |
| | [ElementInfo(Element, RxPath, RxPath, Image, String, Guid)](M_Ranorex_Core_ElementInfo__ctor.md) | Initializes a new instance of the ElementInfo class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Element](P_Ranorex_Core_ElementInfo_Element.md) | The snapshot of the element contained in the element info. |
| | [Id](P_Ranorex_Core_ElementInfo_Id.md) | Gets or sets the unique identifier for the element info. |
| | [LiveElementOrSnapshot](P_Ranorex_Core_ElementInfo_LiveElementOrSnapshot.md) | The live reference element if available, otherwhise the clone of the element contained in the element info. |
| | [LiveReferenceElement](P_Ranorex_Core_ElementInfo_LiveReferenceElement.md) | The instance of the live element this element info was created from. |
| | [Parent](P_Ranorex_Core_ElementInfo_Parent.md) | Gets or sets the parent of this instance. |
| | [Path](P_Ranorex_Core_ElementInfo_Path.md) | The path of the element contained in the element info. |
| | [PathElementMap](P_Ranorex_Core_ElementInfo_PathElementMap.md) | Gets the path element map. |
| | [ReferenceImage](P_Ranorex_Core_ElementInfo_ReferenceImage.md) | A bitmap for reference information (not for image-based, but for reference screenshots) |
| | [ReferencePath](P_Ranorex_Core_ElementInfo_ReferencePath.md) | The full-length reference path if the path was built with StepCostReduce, null otherwise |
| | [RelativePath](P_Ranorex_Core_ElementInfo_RelativePath.md) | The relative path of the element contained in the element info, if a root element was specified when creating the ElementInfo. |
| | [RobustPath](P_Ranorex_Core_ElementInfo_RobustPath.md) | The robust path of the element contained in the element info. |
| | [ScreenShot](P_Ranorex_Core_ElementInfo_ScreenShot.md) | Gets or sets the screen shot of the element. |
| | [SourceName](P_Ranorex_Core_ElementInfo_SourceName.md) | The logical name of the source which created this element info. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clone](M_Ranorex_Core_ElementInfo_Clone.md) | Creates a deep clone of the ElementInfo instance. |
| | [Create(Element, Boolean, Boolean, String)](M_Ranorex_Core_ElementInfo_Create_3.md) | Creates a new element info from a given element. |
| | [Create(Element, RxPath, String, Boolean, Boolean, String)](M_Ranorex_Core_ElementInfo_Create_1.md) | Creates a new element info given an element and a path. |
| | [Create(Element, RxPath, String, Boolean, Boolean, String, Boolean)](M_Ranorex_Core_ElementInfo_Create_2.md) | Creates a new element info given an element and a path. |
| | [Create(Element, Element, RxPath, String, Boolean, Boolean, String, Boolean)](M_Ranorex_Core_ElementInfo_Create.md) | Creates a new element info given an element and a path. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace