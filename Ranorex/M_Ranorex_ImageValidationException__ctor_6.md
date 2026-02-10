# ImageValidationException Constructor (String, Bitmap, Bitmap, Exception)

> **Summary:** Creates a new instance.


| | ImageValidationException Constructor (String, Bitmap, Bitmap, Exception) |
|---|---|

 
> **Summary:** Creates a new instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ImageValidationException(
	string message,
	Bitmap image,
	Bitmap feature,
	Exception innerException
)Public Sub New ( 
	message As String,
	image As Bitmap,
	feature As Bitmap,
	innerException As Exception
)
```

 
#### Parameters
 message Type: System String 
 The exception message. image Type: System.Drawing Bitmap 
 The image in which the feature was searched. feature Type: System.Drawing Bitmap 
 The feature that was searched for. innerException Type: System Exception 
 The inner exception. See Also 
#### Reference
 ImageValidationException Class ImageValidationException Overload Ranorex Namespace