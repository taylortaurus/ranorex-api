# Validate.ContainsImage Method (RepoItemInfo, Bitmap, Imaging.FindOptions, String, Boolean)

> **Summary:** Validates if the screenshot of the specified repository item contains the given image.


| | ValidateContainsImage Method (RepoItemInfo, Bitmap, ImagingFindOptions, String, Boolean) |
|---|---|

 
> **Summary:** Validates if the screenshot of the specified repository item contains the given image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool ContainsImage(
	RepoItemInfo itemInfo,
	Bitmap image,
	ImagingFindOptions findOptions,
	string message,
	bool exceptionOnFail
)Public Shared Function ContainsImage ( 
	itemInfo As RepoItemInfo,
	image As Bitmap,
	findOptions As ImagingFindOptions,
	message As String,
	exceptionOnFail As Boolean
) As Boolean
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. image Type: System.Drawing Bitmap 
 The image to search inside the item screenshot. findOptions Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object. exceptionOnFail Type: System Boolean 
 A value specifying if an exception should be thrown if the validation fails. 
#### Return Value
 Type: Boolean 
 True if the specified image is contained in the screenshot of the itemInfo ; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and exceptionOnFail is true . |

 See Also 
#### Reference
 Validate Class ContainsImage Overload Ranorex Namespace