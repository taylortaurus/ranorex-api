# Validate.CompareImage Method (RepoItemInfo, Bitmap, Imaging.FindOptions)

> **Summary:** Validates if the screenshot of the specified repository item matches the given image.


| | ValidateCompareImage Method (RepoItemInfo, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Validates if the screenshot of the specified repository item matches the given image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void CompareImage(
	RepoItemInfo itemInfo,
	Bitmap image,
	ImagingFindOptions findOptions
)Public Shared Sub CompareImage ( 
	itemInfo As RepoItemInfo,
	image As Bitmap,
	findOptions As ImagingFindOptions
)
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. image Type: System.Drawing Bitmap 
 The image which is compared to the item screenshot. findOptions Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the comparison. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class CompareImage Overload Ranorex Namespace