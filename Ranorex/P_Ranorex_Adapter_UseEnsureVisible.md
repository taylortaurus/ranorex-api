# Adapter.UseEnsureVisible Property

> **Summary:** Gets or sets a value indicating whether EnsureVisible should be called before Click, DoubleClick, or MoveTo actions on this adapter instance.


| | AdapterUseEnsureVisible Property |
|---|---|

 
> **Summary:** Gets or sets a value indicating whether [EnsureVisible ](M_Ranorex_Adapter_EnsureVisible.md) should be called before [Click ](M_Ranorex_Adapter_Click.md), [DoubleClick ](M_Ranorex_Adapter_DoubleClick.md), or [MoveTo ](M_Ranorex_Adapter_MoveTo.md) actions on this adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[TypeConverterAttribute(typeof(NullableBoolTypeConverter))]
public Nullable<bool> UseEnsureVisible { get; set; }<TypeConverterAttribute(GetType(NullableBoolTypeConverter))>
Public Property UseEnsureVisible As Nullable(Of Boolean)
	Get
	Set
```

 
#### Property Value
 Type: Nullable Boolean 
 Set this property to a null reference to use the default value specified by DefaultUseEnsureVisible . See Also 
#### Reference
 Adapter Class Ranorex Namespace