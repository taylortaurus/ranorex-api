# RxPath Methods

> **Summary:** Builds a RanoreXPath for a given element.


| | RxPath Methods |
|---|---|

 
The [RxPath](T_Ranorex_Core_RxPath.md) type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [BuildElementPath(Element, Element, PathBuildMode)](M_Ranorex_Core_RxPath_BuildElementPath.md) | Builds a RanoreXPath for a given element. |
| | [BuildElementPath(Element, Element, PathBuildMode, Boolean)](M_Ranorex_Core_RxPath_BuildElementPath_1.md) | Builds a RanoreXPath for a given element. |
| | [CalcElementScore](M_Ranorex_Core_RxPath_CalcElementScore.md) | Calculates a score for an individual element used for determining the best RxPath layer/step selection. |
| | [ChangePrefix(RxPath, RxPath, RxPath)](M_Ranorex_Core_RxPath_ChangePrefix.md) | Changes a given prefix of an RxPath to a new prefix. |
| | [ChangePrefix(RxPath, RxPath, RxPath, Boolean)](M_Ranorex_Core_RxPath_ChangePrefix_1.md) | Changes a given prefix of an RxPath to a new prefix. |
| | [Clone](M_Ranorex_Core_RxPath_Clone.md) | Creates a clone of the path. |
| | [CompareTo](M_Ranorex_Core_RxPath_CompareTo.md) | Compares the current path with another path. |
| | [Concat](M_Ranorex_Core_RxPath_Concat.md) | Concatenates two paths. |
| | [ConvertToCanonicalAndChain](M_Ranorex_Core_RxPath_ConvertToCanonicalAndChain.md) | Returns a list of predicates iff the preds can be represented as a flat list of predicates. |
| | [Equals](M_Ranorex_Core_RxPath_Equals.md) | Compares an RxPath to an object. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Escape](M_Ranorex_Core_RxPath_Escape.md) | Escapes string values for use within RxPath literals. |
| | [ExtractCommonPrefix](M_Ranorex_Core_RxPath_ExtractCommonPrefix.md) | Extracts the longest common prefix from a list of RxPaths. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetCapabilityForTailNodeTest](M_Ranorex_Core_RxPath_GetCapabilityForTailNodeTest.md) | Map the RxPath nodetest name expression to a capability. |
| | [GetHashCode](M_Ranorex_Core_RxPath_GetHashCode.md) | Calculates a hash value for the RxPath. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetParentPath](M_Ranorex_Core_RxPath_GetParentPath.md) | Returns a path which applies to parent elements of an element with the specified path. |
| | [GetPrefixPath](M_Ranorex_Core_RxPath_GetPrefixPath.md) | Returns a path with the specified number of prefix steps |
| | [GetRxPathTokens](M_Ranorex_Core_RxPath_GetRxPathTokens.md) | Gets the tokens which form an RxPath. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Invert](M_Ranorex_Core_RxPath_Invert.md) | Inverts the specified path. |
| | [IsPrefixOf](M_Ranorex_Core_RxPath_IsPrefixOf.md) | Determines whether the path is a prefix of the specified path. |
| | [IsSimilar](M_Ranorex_Core_RxPath_IsSimilar.md) | Determines whether two paths are similar. Per definition, paths are similar if they could yield an intersecting set of result elements. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Core_RxPath_Parse.md) | Parses a [String](https://docs.microsoft.com/dotnet/api/system.string) into an RxPath. |
| | [RemovePrefix](M_Ranorex_Core_RxPath_RemovePrefix.md) | Removes a given prefix from a specific path. |
| | [ToResolvedString](M_Ranorex_Core_RxPath_ToResolvedString.md) | Converts the RxPath to its string representation, with the variables resolved to their current values. |
| | [ToString](M_Ranorex_Core_RxPath_ToString.md) | Converts the RxPath to its string representation. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [ToStringSteps](M_Ranorex_Core_RxPath_ToStringSteps.md) | Creates a list of strings where each location step in the RxPath corresponds to one string. |
| | [TryCreate](M_Ranorex_Core_RxPath_TryCreate.md) | Tries to create an [RxPath](T_Ranorex_Core_RxPath.md) instance. |
| | [Unescape](M_Ranorex_Core_RxPath_Unescape.md) | Unescapes string values used within RxPath literals. |

 Top See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace