# CompressedImage Class

> **Summary:** Represents an image where the image data is internally stored in a byte array, compressed according to the specified image format (PNG by default).


| | CompressedImage Class |
|---|---|

 
> **Summary:** Represents an image where the image data is internally stored in a byte array, compressed according to the specified image format (PNG by default).
 Inheritance Hierarchy System Object 
 Ranorex CompressedImage 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public sealed class CompressedImage<SerializableAttribute>
Public NotInheritable Class CompressedImage
```

 
The CompressedImage type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [CompressedImage(Image)](M_Ranorex_CompressedImage__ctor.md) | Creates a new compressed PNG image out of a given image. |
| | [CompressedImage(String)](M_Ranorex_CompressedImage__ctor_3.md) | Initializes a new instance of the CompressedImage class from a base64 string. |
| | [CompressedImage(Image, ImageFormat)](M_Ranorex_CompressedImage__ctor_1.md) | Creates a new compressed image out of a given image. |
| | [CompressedImage(Image, ImageFormat, Int32)](M_Ranorex_CompressedImage__ctor_2.md) | Creates a new compressed image out of a given image. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Guid](P_Ranorex_CompressedImage_Guid.md) | A unique ID identifying the image. The Guid is chosen randomly and not connected to the image content in any way. |
| | [Image](P_Ranorex_CompressedImage_Image.md) | The reconstructed image from the compressed data. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clone](M_Ranorex_CompressedImage_Clone.md) | Creates a clone of this instance. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Store](M_Ranorex_CompressedImage_Store.md) | Writes the compressed data to a file. |
| | [ToBase64String](M_Ranorex_CompressedImage_ToBase64String.md) | Creates a Base64 string representation of this instance. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [ (CompressedImage to Bitmap)](M_Ranorex_CompressedImage_op_Implicit.md) | Implicitly casts a CompressedImage object to a [Bitmap](https://docs.microsoft.com/dotnet/api/system.drawing.bitmap). |

 Top See Also 
#### Reference
 Ranorex Namespace