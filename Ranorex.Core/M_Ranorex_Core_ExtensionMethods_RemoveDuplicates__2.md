# ExtensionMethods.RemoveDuplicates(T, S) Method

> **Summary:** Removes duplicates from a list using the provided identity mapping function.


| | ExtensionMethodsRemoveDuplicatesT, S Method |
|---|---|

 
> **Summary:** Removes duplicates from a list using the provided identity mapping function.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static List<T> RemoveDuplicates<T, S>(
	ICollection<T> srcCollection,
	ExtensionMethodsMapDelegate<T, S> identFunc
)
Public Shared Function RemoveDuplicates(Of T, S) ( 
	srcCollection As ICollection(Of T),
	identFunc As ExtensionMethodsMapDelegate(Of T, S)
) As List(Of T)
```

 
#### Parameters
 srcCollection Type: System.Collections.Generic ICollection T 
 The collection to remove the duplicates from. identFunc Type: Ranorex.Core ExtensionMethods MapDelegate T , S 
 The identity mapping function to apply to the items in the collection. 
#### Type Parameters
 T The type of the items in the collection. S The type of the item identity. 
#### Return Value
 Type: List T 
 A new list containing all elements from the source collection, without duplicates. See Also 
#### Reference
 ExtensionMethods Class Ranorex.Core Namespace