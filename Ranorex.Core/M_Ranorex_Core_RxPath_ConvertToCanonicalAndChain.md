# RxPath.ConvertToCanonicalAndChain Method

> **Summary:** Returns a list of predicates iff the preds can be represented as a flat list of predicates.


| | RxPathConvertToCanonicalAndChain Method |
|---|---|

 
> **Summary:** Returns a list of predicates iff the preds can be represented as a flat list of predicates.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IList<ComparisonPredicate> ConvertToCanonicalAndChain(
	IList<IPredicate> preds
)Public Shared Function ConvertToCanonicalAndChain ( 
	preds As IList(Of IPredicate)
) As IList(Of ComparisonPredicate)
```

 
#### Parameters
 preds Type: System.Collections.Generic IList IPredicate 
 The predicates to convert. 
#### Return Value
 Type: IList ComparisonPredicate 
 A flat list of predicates. See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace