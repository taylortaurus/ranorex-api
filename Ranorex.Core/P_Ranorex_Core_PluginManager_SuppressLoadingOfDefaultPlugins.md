# PluginManager.SuppressLoadingOfDefaultPlugins Property

> **Summary:** Gets or sets a value specifying whether the loading of the default plugins is suppressed.


| | PluginManagerSuppressLoadingOfDefaultPlugins Property |
|---|---|

 
> **Summary:** Gets or sets a value specifying whether the loading of the default plugins is suppressed.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool SuppressLoadingOfDefaultPlugins { get; set; }Public Property SuppressLoadingOfDefaultPlugins As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean Remarks Whenever the ElementEngine is accessed, the default plugins are loaded (if not already loaded, see LoadDefaultPlugins ). If you want to suppress this behavior, set this property to true before accessing the ElementEngine the first time. See Also 
#### Reference
 PluginManager Class Ranorex.Core Namespace