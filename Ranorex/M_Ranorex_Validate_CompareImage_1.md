# Validate.CompareImage Method (Element, Bitmap, Imaging.FindOptions, String)

> **Summary:** Validates if the screenshot of the specified element matches the given image.


| | ValidateCompareImage Method (Element, Bitmap, ImagingFindOptions, String) |
|---|---|

 
> **Summary:** Validates if the screenshot of the specified element matches the given image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void CompareImage(
	Element element,
	Bitmap image,
	ImagingFindOptions findOptions,
	string message
)Public Shared Sub CompareImage ( 
	element As Element,
	image As Bitmap,
	findOptions As ImagingFindOptions,
	message As String
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to take the screenshot from. image Type: System.Drawing Bitmap 
 The image which is compared to the element screenshot. findOptions Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the comparison. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the element . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class CompareImage Overload Ranorex Namespace