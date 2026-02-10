# WebDocument.CheckDuplicateElementIds Method

> **Summary:** Checks the WebDocument (not including child frames) for duplicate element 'id' attributes.


| | WebDocumentCheckDuplicateElementIds Method |
|---|---|

 
> **Summary:** Checks the WebDocument (not including child frames) for duplicate element 'id' attributes.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool CheckDuplicateElementIds(
	out string duplicatesText
)Public Function CheckDuplicateElementIds ( 
	<OutAttribute> ByRef duplicatesText As String
) As Boolean
```

 
#### Parameters
 duplicatesText Type: System String 
 A list of id's found which are used on multiple html elements. 
#### Return Value
 Type: Boolean 
 Returns 'True' if no duplicates were found. See Also 
#### Reference
 WebDocument Class Ranorex Namespace