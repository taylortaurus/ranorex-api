# ExtensionMethods.SequenceEqual(T) Method

> **Summary:** Determines whether two lists are equal by comparing their elements.


| | ExtensionMethodsSequenceEqualT Method |
|---|---|

 
> **Summary:** Determines whether two lists are equal by comparing their elements.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool SequenceEqual<T>(
	IList<T> a,
	IList<T> b
)
Public Shared Function SequenceEqual(Of T) ( 
	a As IList(Of T),
	b As IList(Of T)
) As Boolean
```

 
#### Parameters
 a Type: System.Collections.Generic IList T 
 The first list. b Type: System.Collections.Generic IList T 
 The second list. 
#### Type Parameters
 T The type of the items in the lists. 
#### Return Value
 Type: Boolean 
 True if the two lists contain the same elements in the same order; otherwise false . See Also 
#### Reference
 ExtensionMethods Class Ranorex.Core Namespace