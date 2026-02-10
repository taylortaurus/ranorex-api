# Location Class

> **Summary:** Represents an abstract, relative location within an element or on the screen.


| | Location Class |
|---|---|

 
> **Summary:** Represents an abstract, relative location within an element or on the screen.
 Inheritance Hierarchy System Object 
 Ranorex Location 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
[TypeConverterAttribute(typeof(LocationLocationConverter))]
public class Location : IEquatable<Location><SerializableAttribute>
<TypeConverterAttribute(GetType(LocationLocationConverter))>
Public Class Location
	Implements IEquatable(Of Location)
```

 
The Location type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Location ](M_Ranorex_Location__ctor.md) | Initializes a new instance of the Location class. This is equivalent to using 'Location.Center'. |
| | [Location(Bitmap)](M_Ranorex_Location__ctor_2.md) | Initializes a new instance of the Location class specifying an image to search for. |
| | [Location(Point)](M_Ranorex_Location__ctor_6.md) | Initializes a new instance of the Location class, using a pixel value. |
| | [Location(PointF)](M_Ranorex_Location__ctor_7.md) | Initializes a new instance of the Location class, using a proportional position. |
| | [Location(Double, Double)](M_Ranorex_Location__ctor_1.md) | Initializes a new instance of the Location class, using a proportional position. |
| | [Location(Bitmap, Imaging FindOptions)](M_Ranorex_Location__ctor_3.md) | Initializes a new instance of the Location class specifying an image to search for using the specified options. |
| | [Location(Bitmap, Location)](M_Ranorex_Location__ctor_4.md) | Initializes a new instance of the Location class specifying an image to search for and a relative location inside the found image. |
| | [Location(Int32, Int32)](M_Ranorex_Location__ctor_8.md) | Initializes a new instance of the Location class, using a pixel value. |
| | [Location(Bitmap, Location, Imaging FindOptions)](M_Ranorex_Location__ctor_5.md) | Initializes a new instance of the Location class using an image to search for and a relative location inside the found image. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Center](P_Ranorex_Location_Center.md) | Represents the center of an element. |
| | [CenterLeft](P_Ranorex_Location_CenterLeft.md) | Represents the left center location of an element. |
| | [CenterRight](P_Ranorex_Location_CenterRight.md) | Represents the center right location of an element. |
| | [Feature](P_Ranorex_Location_Feature.md) | Gets or sets an image that should be searched inside an element. |
| | [FeatureOptions](P_Ranorex_Location_FeatureOptions.md) | Gets or sets the options for searching the [Feature](P_Ranorex_Location_Feature.md) image. |
| | [FixedLocation](P_Ranorex_Location_FixedLocation.md) | Gets the relative pixel location if [IsFixed](P_Ranorex_Location_IsFixed.md) is true. Throws an exception if the location is proportional. |
| | [IsFixed](P_Ranorex_Location_IsFixed.md) | Gets a value indicating whether this instance is fixed, i.e. has a fixed pixel value. |
| | [IsImageBased](P_Ranorex_Location_IsImageBased.md) | Gets a value indicating whether this instance searches for a [Feature](P_Ranorex_Location_Feature.md) image inside an element to get a relative offset inside the element. |
| | [IsProportional](P_Ranorex_Location_IsProportional.md) | Gets a value indicating whether this instance is proportional, i.e. is proportional to the width and height of the element. |
| | [LowerCenter](P_Ranorex_Location_LowerCenter.md) | Represents the lower center location of an element. |
| | [LowerLeft](P_Ranorex_Location_LowerLeft.md) | Represents the lower left corner of an element. |
| | [LowerRight](P_Ranorex_Location_LowerRight.md) | Represents the lower right corner of an element. |
| | [ProportionalLocation](P_Ranorex_Location_ProportionalLocation.md) | Gets the proportional location if [IsFixed](P_Ranorex_Location_IsFixed.md) is false. Throws an exception if the location is fixed. |
| | [StandardValues](P_Ranorex_Location_StandardValues.md) | Gets an array of the standard locations. |
| | [UpperCenter](P_Ranorex_Location_UpperCenter.md) | Represents the upper center location of an element. |
| | [UpperLeft](P_Ranorex_Location_UpperLeft.md) | Represents the upper left corner of an element. |
| | [UpperRight](P_Ranorex_Location_UpperRight.md) | Represents the upper right corner of an element. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clone](M_Ranorex_Location_Clone.md) | Creates a new instance that is equal to this instance. |
| | [Equals(Object)](M_Ranorex_Location_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to the current Location . (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(Location)](M_Ranorex_Location_Equals.md) | Indicates whether the current object is equal to another object of the same type. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetElementLocation](M_Ranorex_Location_GetElementLocation.md) | Gets the coordinates of a given Location corresponding to the specified element. |
| | [GetHashCode](M_Ranorex_Location_GetHashCode.md) | Serves as a hash function for a particular type. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetLocationForRect](M_Ranorex_Location_GetLocationForRect.md) | Gets the coordinates of a given Location corresponding to the specified rectangle. |
| | [GetScreenLocation](M_Ranorex_Location_GetScreenLocation.md) | Gets the screen coordinates of a given Location corresponding to the specified element. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Location_Parse.md) | Creates a new instance of the Location class from its string representation. |
| | [ToString](M_Ranorex_Location_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the current Location . (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [TryParse](M_Ranorex_Location_TryParse.md) | Tries to creates a new instance of the Location class from its string representation. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_Location_op_Equality.md) | Implements the operator ==. |
| | [ (Bitmap to Location)](M_Ranorex_Location_op_Implicit.md) | Performs an implicit conversion from [Bitmap](https://docs.microsoft.com/dotnet/api/system.drawing.bitmap) to Location . |
| | [ (Point to Location)](M_Ranorex_Location_op_Implicit_1.md) | Performs an implicit conversion from [Point](https://docs.microsoft.com/dotnet/api/system.drawing.point) to Location . |
| | [ (PointF to Location)](M_Ranorex_Location_op_Implicit_2.md) | Performs an implicit conversion from [PointF](https://docs.microsoft.com/dotnet/api/system.drawing.pointf) to Location . |
| | [ (String to Location)](M_Ranorex_Location_op_Implicit_3.md) | Performs an implicit conversion from [String](https://docs.microsoft.com/dotnet/api/system.string) to Location . |
| | [Inequality](M_Ranorex_Location_op_Inequality.md) | Implements the operator !=. |

 Top Remarks A location is a relative offset inside an element. It can either be specified by a fixed pixel value (x,y), a percentage of an element's height or width (e.g. Center , UpperRight ), or an image that should be found inside the element. See Also 
#### Reference
 Ranorex Namespace