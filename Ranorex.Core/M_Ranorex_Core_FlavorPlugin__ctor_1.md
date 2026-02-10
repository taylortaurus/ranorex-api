# FlavorPlugin Constructor (String, String, String, IList(Capability), IList(Flavor), IList(LineageGlueRule), IList(KeyValuePair(String, Type)), IList(Configuration.CustomConfigurationParam))

> **Summary:** Constructs a flavor plugin.


| | FlavorPlugin Constructor (String, String, String, IListCapability, IListFlavor, IListLineageGlueRule, IListKeyValuePairString, Type, IListConfigurationCustomConfigurationParam) |
|---|---|

 
> **Summary:** Constructs a flavor plugin.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected FlavorPlugin(
	string name,
	string description,
	string url,
	IList<Capability> capabilites,
	IList<Flavor> flavors,
	IList<LineageGlueRule> glueRules,
	IList<KeyValuePair<string, Type>> adapterTypes,
	IList<ConfigurationCustomConfigurationParam> configurationParams
)Protected Sub New ( 
	name As String,
	description As String,
	url As String,
	capabilites As IList(Of Capability),
	flavors As IList(Of Flavor),
	glueRules As IList(Of LineageGlueRule),
	adapterTypes As IList(Of KeyValuePair(Of String, Type)),
	configurationParams As IList(Of ConfigurationCustomConfigurationParam)
)
```

 
#### Parameters
 name Type: System String 
 The name of this plugin. description Type: System String 
 A short description for this plugin. url Type: System String 
 An optional URL for a website containing plugin information. capabilites Type: System.Collections.Generic IList Capability 
 A list of capabilities that the plugin provides. flavors Type: System.Collections.Generic IList Flavor 
 A list of flavors that the plugin provides. glueRules Type: System.Collections.Generic IList LineageGlueRule 
 A list of glue rules that the plugin provides. adapterTypes Type: System.Collections.Generic IList KeyValuePair String , Type 
 A list of adapter types that the plugin provides. configurationParams Type: System.Collections.Generic IList Configuration CustomConfigurationParam 
 A list of configuration parameters that the plugin provides. See Also 
#### Reference
 FlavorPlugin Class FlavorPlugin Overload Ranorex.Core Namespace