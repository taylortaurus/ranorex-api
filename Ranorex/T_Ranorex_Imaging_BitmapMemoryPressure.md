# Imaging.BitmapMemoryPressure Class

> **Summary:** Adds memory pressure to a bitmap.


| | ImagingBitmapMemoryPressure Class |
|---|---|

 
> **Summary:** Adds memory pressure to a bitmap.
 Inheritance Hierarchy System Object 
 Ranorex Imaging BitmapMemoryPressure 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class BitmapMemoryPressure<SerializableAttribute>
Public Class BitmapMemoryPressure
```

 
The Imaging BitmapMemoryPressure type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [Add(Bitmap)](M_Ranorex_Imaging_BitmapMemoryPressure_Add.md) | Adds memory pressure to the bitmap. |
| | [Add(Image)](M_Ranorex_Imaging_BitmapMemoryPressure_Add_1.md) | Adds memory pressure to the image if it is a [Bitmap](https://docs.microsoft.com/dotnet/api/system.drawing.bitmap). |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](M_Ranorex_Imaging_BitmapMemoryPressure_Finalize.md) | Finalizes an instance of this class. (Overrides [Object Finalize ](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Remarks The .NET Bitmap class does not handle garbage collection very well, because most of the memory needed by such instances are unmanaged. This class provides memory management for Bitmap instances without the need to dispose each instance. 
This is done by adding an object to the [Tag](https://docs.microsoft.com/dotnet/api/system.drawing.image.tag#System_Drawing_Image_Tag) property that tracks the unmanaged memory of the bitmap.
 See Also 
#### Reference
 Ranorex Namespace