# RxPath.CalcElementScore Method

> **Summary:** Calculates a score for an individual element used for determining the best RxPath layer/step selection.


| | RxPathCalcElementScore Method |
|---|---|

 
> **Summary:** Calculates a score for an individual element used for determining the best RxPath layer/step selection.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int CalcElementScore(
	Element e,
	out RxPathCostInfo rawCost
)Public Shared Function CalcElementScore ( 
	e As Element,
	<OutAttribute> ByRef rawCost As RxPathCostInfo
) As Integer
```

 
#### Parameters
 e Type: Ranorex.Core Element 
 The element. rawCost Type: Ranorex.Core RxPath CostInfo 
 Detailed cost values. 
#### Return Value
 Type: Int32 
 The cost value, higher is better. See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace