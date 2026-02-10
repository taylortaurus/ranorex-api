# Imaging Class

> **Summary:** Provides methods to create screenshots of elements, to search for images, and for image processing.


| | Imaging Class |
|---|---|

 
> **Summary:** Provides methods to create screenshots of elements, to search for images, and for image processing.
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex Imaging 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class Imaging : MarshalByRefObjectPublic Class Imaging
	Inherits MarshalByRefObject
```

 
The Imaging type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Imaging](M_Ranorex_Imaging__ctor.md) | Initializes a new instance of the Imaging class |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [UseMultiThreading](P_Ranorex_Imaging_UseMultiThreading.md) | Gets a sets a value disabling or enabling multi-threading for [Contains(Element, Bitmap)](M_Ranorex_Imaging_Contains.md) or [Find(Element, Bitmap)](M_Ranorex_Imaging_Find.md) operations. True by default. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CaptureCompressedImage(Adapter)](M_Ranorex_Imaging_CaptureCompressedImage.md) | Captures a compressed image of an adapter. |
| | [CaptureCompressedImage(Element)](M_Ranorex_Imaging_CaptureCompressedImage_1.md) | Captures a compressed image of an element. |
| | [CaptureDesktopImage(Rectangle)](M_Ranorex_Imaging_CaptureDesktopImage_1.md) | Captures an image region from the desktop. |
| | [CaptureDesktopImage(Element)](M_Ranorex_Imaging_CaptureDesktopImage.md) | Captures an image of element from the desktop. |
| | [CaptureDesktopImagesWithSurroundingArea](M_Ranorex_Imaging_CaptureDesktopImagesWithSurroundingArea.md) | Captures an image of the of the element and its surrounding area from the desktop, creating two images, with different borders and sizes. |
| | [CaptureDesktopImageWithSurroundingArea](M_Ranorex_Imaging_CaptureDesktopImageWithSurroundingArea.md) | Captures an image of the of the element and its surrounding area from the desktop. |
| | [CaptureImage(Element)](M_Ranorex_Imaging_CaptureImage.md) | Captures an image of an element. |
| | [CaptureImage(Element, Int32, Boolean)](M_Ranorex_Imaging_CaptureImage_1.md) | Captures an image of an element. |
| | [CaptureImageAuto(Element)](M_Ranorex_Imaging_CaptureImageAuto.md) | Captures an image of the element even if it is hidden by other elements. If this does not succeed, the visible portion of the element is captured using a screenshot. |
| | [CaptureImageAuto(Element, Boolean)](M_Ranorex_Imaging_CaptureImageAuto_1.md) | Captures an image of the element even if it is hidden by other elements. If this does not succeed, the visible portion of the element is captured using a screenshot. |
| | [CaptureImageHidden(IntPtr)](M_Ranorex_Imaging_CaptureImageHidden_1.md) | Captures an image of the window even if it is hidden by other windows. |
| | [CaptureImageHidden(Element)](M_Ranorex_Imaging_CaptureImageHidden.md) | Captures an image of the element even if it is hidden by other elements. |
| | [Compare(Bitmap, Bitmap)](M_Ranorex_Imaging_Compare_1.md) | Compares imageA and imageB and returns their similarity. |
| | [Compare(Bitmap, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_Compare_2.md) | Compares image and feature and returns whether their similarity is greater than or equal to the value specified by options .[Similarity](P_Ranorex_Imaging_FindOptions_Similarity.md). |
| | [Compare(Bitmap, Bitmap, Double)](M_Ranorex_Imaging_Compare_3.md) | Compares imageA and imageB and returns whether their similarity is greater than or equal to similarity . |
| | [Compare(Element, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_Compare.md) | Compares the specified feature with (a screenshot of) the element and returns whether their similarity is greater than or equal to the value specified by options .[Similarity](P_Ranorex_Imaging_FindOptions_Similarity.md). |
| | [Contains(Bitmap, Bitmap)](M_Ranorex_Imaging_Contains_2.md) | Searches for the specified feature in the image using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md) and returns whether the feature is found. |
| | [Contains(Element, Bitmap)](M_Ranorex_Imaging_Contains.md) | Searches for the specified feature in (a screenshot of) the element using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md) and returns whether the feature is found. |
| | [Contains(Bitmap, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_Contains_3.md) | Searches for the specified feature in the image and returns whether the feature is found. |
| | [Contains(Element, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_Contains_1.md) | Searches for the specified feature in (a screenshot of) the element and returns whether the feature is found. |
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Crop](M_Ranorex_Imaging_Crop.md) | Crops the given image by the specified rectangle. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Find(Bitmap, Bitmap)](M_Ranorex_Imaging_Find_2.md) | Searches for the specified feature in the image and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md). |
| | [Find(Element, Bitmap)](M_Ranorex_Imaging_Find.md) | Searches for the specified feature in (a screenshot of) the element and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md). |
| | [Find(Bitmap, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_Find_3.md) | Searches for the specified feature in the image and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es. |
| | [Find(Element, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_Find_1.md) | Searches for the specified feature in (a screenshot of) the element and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es. |
| | [FindSingle(Bitmap, Bitmap)](M_Ranorex_Imaging_FindSingle_2.md) | Searches for the specified feature in the image using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md). |
| | [FindSingle(Element, Bitmap)](M_Ranorex_Imaging_FindSingle.md) | Searches for the specified feature in (a screenshot of) the element using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md). |
| | [FindSingle(Bitmap, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_FindSingle_3.md) | Searches for the specified feature in the image . |
| | [FindSingle(Element, Bitmap, Imaging FindOptions)](M_Ranorex_Imaging_FindSingle_1.md) | Searches for the specified feature in (a screenshot of) the element . |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Load](M_Ranorex_Imaging_Load.md) | Loads a bitmap file. |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Resize(Bitmap, Double)](M_Ranorex_Imaging_Resize.md) | Resizes the input image. |
| | [Resize(Bitmap, Double, Double)](M_Ranorex_Imaging_Resize_1.md) | Resizes the input image. |
| | [Resize(Bitmap, Int32, Int32)](M_Ranorex_Imaging_Resize_2.md) | Resizes the input image. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [TryFindSingle(Bitmap, Bitmap, Imaging Match )](M_Ranorex_Imaging_TryFindSingle_3.md) | Tries to find the specified feature in the image using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md). |
| | [TryFindSingle(Element, Bitmap, Imaging Match )](M_Ranorex_Imaging_TryFindSingle_1.md) | Tries to find the specified feature in (a screenshot of) the element using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md). |
| | [TryFindSingle(Bitmap, Bitmap, Imaging FindOptions, Imaging Match )](M_Ranorex_Imaging_TryFindSingle_2.md) | Tries to find the specified feature in the image . |
| | [TryFindSingle(Element, Bitmap, Imaging FindOptions, Imaging Match )](M_Ranorex_Imaging_TryFindSingle.md) | Tries to find the specified feature in (a screenshot of) the element . |

 Top See Also 
#### Reference
 Ranorex Namespace