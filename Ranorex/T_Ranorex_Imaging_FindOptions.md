# Imaging.FindOptions Class

> **Summary:** Defines options for image find methods (see Find(Element, Bitmap) and FindSingle(Element, Bitmap) methods).


| | ImagingFindOptions Class |
|---|---|

 
> **Summary:** Defines options for image find methods (see [Find(Element, Bitmap)](M_Ranorex_Imaging_Find.md) and [FindSingle(Element, Bitmap)](M_Ranorex_Imaging_FindSingle.md) methods).
 Inheritance Hierarchy System Object 
 Ranorex Imaging FindOptions 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class FindOptions : IFormattable, 
	IEquatable<ImagingFindOptions>Public NotInheritable Class FindOptions
	Implements IFormattable, IEquatable(Of ImagingFindOptions)
```

 
The Imaging FindOptions type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Imaging FindOptions ](M_Ranorex_Imaging_FindOptions__ctor.md) | Creates a new instance. |
| | [Imaging FindOptions(Double)](M_Ranorex_Imaging_FindOptions__ctor_2.md) | Creates a new instance. |
| | [Imaging FindOptions(Rectangle)](M_Ranorex_Imaging_FindOptions__ctor_9.md) | Creates a new instance. |
| | [Imaging FindOptions(Imaging Preprocessings)](M_Ranorex_Imaging_FindOptions__ctor_1.md) | Creates a new instance. |
| | [Imaging FindOptions(Double, Imaging Preprocessings)](M_Ranorex_Imaging_FindOptions__ctor_3.md) | Creates a new instance. |
| | [Imaging FindOptions(Double, Imaging Preprocessings, Rectangle)](M_Ranorex_Imaging_FindOptions__ctor_4.md) | Creates a new instance. |
| | [Imaging FindOptions(Double, Imaging Preprocessings, Rectangle, Boolean)](M_Ranorex_Imaging_FindOptions__ctor_5.md) | Creates a new instance. |
| | [Imaging FindOptions(Double, Imaging Preprocessings, Rectangle, Boolean, Double)](M_Ranorex_Imaging_FindOptions__ctor_6.md) | Creates a new instance. |
| | [Imaging FindOptions(Double, Imaging Preprocessings, Rectangle, Boolean, Double, Duration)](M_Ranorex_Imaging_FindOptions__ctor_7.md) | Creates a new instance. |
| | [Imaging FindOptions(Double, Imaging Preprocessings, Rectangle, Boolean, Double, Duration, IList Rectangle )](M_Ranorex_Imaging_FindOptions__ctor_8.md) | Creates a new instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [BestMatch](P_Ranorex_Imaging_FindOptions_BestMatch.md) | Gets or set a value specifying if the best ( true ) or the first ( false ) match found in a call to [FindSingle(Element, Bitmap)](M_Ranorex_Imaging_FindSingle.md) should be returned. |
| | [Clipping](P_Ranorex_Imaging_FindOptions_Clipping.md) | Gets or sets a clipping rectangle in the image that defines the region where the search takes place, i.e. not the whole image is searched but only this rectangle inside it. |
| | [Default](P_Ranorex_Imaging_FindOptions_Default.md) | Gets or set the default options for image find methods. |
| | [DownsizeTargetCosts](P_Ranorex_Imaging_FindOptions_DownsizeTargetCosts.md) | Gets or sets a value that defines the estimated costs (time) for searching an image. If [Downsize](T_Ranorex_Imaging_Preprocessings.md) is set as a preprocessing step, the image and feature bitmaps are tried to be downsized so that the estimated search costs match this value. |
| | [IgnoreRectangles](P_Ranorex_Imaging_FindOptions_IgnoreRectangles.md) | Gets or sets a list of ignoring rectangles in the image which define regions the search ignores, i.e. the whole image is searched except the defined region. |
| | [Preprocessing](P_Ranorex_Imaging_FindOptions_Preprocessing.md) | Gets or sets the preprocessing steps that are performed to the image and the feature bitmaps before searching. |
| | [Similarity](P_Ranorex_Imaging_FindOptions_Similarity.md) | Gets or sets the minimum similarity that the feature needs to have with the image to be considered a match. |
| | [Timeout](P_Ranorex_Imaging_FindOptions_Timeout.md) | Gets or sets the timeout used to search for the specified feature. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clone](M_Ranorex_Imaging_FindOptions_Clone.md) | Creates a new Imaging FindOptions instance with the same values as this instance. |
| | [Equals(Object)](M_Ranorex_Imaging_FindOptions_Equals_2.md) | Determines whether this instance is equal to obj . (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(Imaging FindOptions)](M_Ranorex_Imaging_FindOptions_Equals.md) | Indicates whether the current object is equal to another object of the same type. |
| | [Equals(Imaging FindOptions, Imaging FindOptions)](M_Ranorex_Imaging_FindOptions_Equals_1.md) | Returns true if the two instances are equal. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Imaging_FindOptions_GetHashCode.md) | Returns a static, very poor performing hash code! (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Imaging_FindOptions_Parse.md) | Parses the given [String](https://docs.microsoft.com/dotnet/api/system.string) and returns a new Imaging FindOptions instance. |
| | [ToString ](M_Ranorex_Imaging_FindOptions_ToString.md) | Returns a string representation of the instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [ToString(String)](M_Ranorex_Imaging_FindOptions_ToString_1.md) | Returns a string representation of the instance using the specified format. |
| | [ToString(String, IFormatProvider)](M_Ranorex_Imaging_FindOptions_ToString_2.md) | Returns a string representation of the instance using the specified format. |
| | [TryParse](M_Ranorex_Imaging_FindOptions_TryParse.md) | Tries parsing the given [String](https://docs.microsoft.com/dotnet/api/system.string) to a Imaging FindOptions instance. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_Imaging_FindOptions_op_Equality.md) | Implements the operator ==. |
| | [Inequality](M_Ranorex_Imaging_FindOptions_op_Inequality.md) | Implements the operator !=. |

 Top See Also 
#### Reference
 Ranorex Namespace