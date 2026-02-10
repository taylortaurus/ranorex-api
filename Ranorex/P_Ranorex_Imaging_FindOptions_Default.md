# Imaging.FindOptions.Default Property

> **Summary:** Gets or set the default options for image find methods.


| | ImagingFindOptionsDefault Property |
|---|---|

 
> **Summary:** Gets or set the default options for image find methods.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ImagingFindOptions Default { get; set; }Public Shared Property Default As ImagingFindOptions
	Get
	Set
```

 
#### Property Value
 Type: Imaging FindOptions Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If setting this property to null . |

 Remarks Change the default options by assigning a new instance to this property. Changing a property value on the instance returned by this property won't change the default options, but only the returned instance; i.e. 
```csharp
CopyRanorex.Imaging.FindOptions.Default.Similarity = 0.95;
```

 won't change the default value for Similarity , but the following line will: 
```csharp
CopyRanorex.Imaging.FindOptions.Default = new Ranorex.Imaging.FindOptions(0.95);
```

 See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace