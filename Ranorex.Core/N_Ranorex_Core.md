# Ranorex.Core Namespace

> **Summary:** Provides classes that implement the core functionality of the Ranorex framework.


| | Ranorex.Core Namespace |
|---|---|

 
> **Summary:** Provides classes that implement the core functionality of the Ranorex framework.
 Classes 
| | Class | Description |
|---|---|---|
| | [ActionDescriptor](T_Ranorex_Core_ActionDescriptor.md) | A descriptor for actions which are essentially methods. |
| | [ActionDescriptor Argument](T_Ranorex_Core_ActionDescriptor_Argument.md) | Represents an argument of an action, consisting of a name, type, and description. |
| | [AttributeDescriptor](T_Ranorex_Core_AttributeDescriptor.md) | A descriptor for element attributes. |
| | [AttributeDescriptor WeightResolvingEventArgs](T_Ranorex_Core_AttributeDescriptor_WeightResolvingEventArgs.md) | Event args for the WeightResolving event. The Weight property can be dynamically changed be the handler. |
| | [CachedResourceManager](T_Ranorex_Core_CachedResourceManager.md) | A wrapper around a default [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager) instance that caches retrieved objects. |
| | [CacheSessionContext](T_Ranorex_Core_CacheSessionContext.md) | Represents a scope wherein a CacheSession is active. |
| | [Capability](T_Ranorex_Core_Capability.md) | A capability is a logical grouping of actions and attributes which belong together. |
| | [CommandLine](T_Ranorex_Core_CommandLine.md) | Represents command line arguments passed to an application. |
| | [Configuration](T_Ranorex_Core_Configuration.md) | Contains Ranorex configuration settings. |
| | [Configuration AbstractConfig](T_Ranorex_Core_Configuration_AbstractConfig.md) | Base class for configuration wrapper classes that make configuration parameter easily accessible. |
| | [Configuration AdapterConfig](T_Ranorex_Core_Configuration_AdapterConfig.md) | A collection of configuration parameters for the [Adapter](../Ranorex/T_Ranorex_Adapter.md) class. |
| | [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md) | Represents a single configuration parameter with a name, type and default and current value. |
| | [Configuration CustomConfigurationParam](T_Ranorex_Core_Configuration_CustomConfigurationParam.md) | Represents a custom configuration parameter that can be registered at runtime (see [Register(Configuration CustomConfigurationParam)](M_Ranorex_Core_Configuration_Register.md) method). |
| | [Configuration DebuggerConfiguration](T_Ranorex_Core_Configuration_DebuggerConfiguration.md) | A collection of configuration parameters regarding debugging in Studio. |
| | [Configuration EffectiveDataSetDialogConfig](T_Ranorex_Core_Configuration_EffectiveDataSetDialogConfig.md) | A collection of configuration parameters for the EffectiveDataSetDialog. |
| | [Configuration ImagingConfig](T_Ranorex_Core_Configuration_ImagingConfig.md) | A collection of configuration parameters for [Imaging](../Ranorex/T_Ranorex_Imaging.md) operations. |
| | [Configuration InputConfig](T_Ranorex_Core_Configuration_InputConfig.md) | A collection of configuration parameters for keyboard/mouse input. |
| | [Configuration KeyboardConfig](T_Ranorex_Core_Configuration_KeyboardConfig.md) | A collection of configuration parameters for the [Keyboard](../Ranorex/T_Ranorex_Keyboard.md) class. |
| | [Configuration KeyValueStoreData](T_Ranorex_Core_Configuration_KeyValueStoreData.md) | A collection of configuration parameters for the NewRecordingDialog. |
| | [Configuration ManageMobileDevicesFormConfig](T_Ranorex_Core_Configuration_ManageMobileDevicesFormConfig.md) | A collection of configuration parameters for the ManageMobileDevicesForm. |
| | [Configuration ModuleGroupBindingDialogConfig](T_Ranorex_Core_Configuration_ModuleGroupBindingDialogConfig.md) | A collection of configuration parameters for the ModuleGroupBindingDialog. |
| | [Configuration PluginsConfig](T_Ranorex_Core_Configuration_PluginsConfig.md) | A collection of configuration parameters that are specific to Ranorex plugins. |
| | [Configuration PluginsConfig Win32Config](T_Ranorex_Core_Configuration_PluginsConfig_Win32Config.md) | A collection of configuration parameters for the Win32 plugin. |
| | [Configuration PointerConfig](T_Ranorex_Core_Configuration_PointerConfig.md) | A collection of configuration parameters for the [Mouse](../Ranorex/T_Ranorex_Mouse.md) and [Touch](../Ranorex/T_Ranorex_Touch.md) classes. |
| | [Configuration RecorderConfig](T_Ranorex_Core_Configuration_RecorderConfig.md) | A collection of recording configuration parameters. |
| | [Configuration ReportConfig](T_Ranorex_Core_Configuration_ReportConfig.md) | A collection of configuration parameters that apply to all Ranorex reports. |
| | [Configuration RepositoryConfig](T_Ranorex_Core_Configuration_RepositoryConfig.md) | A collection of repository configuration parameters. |
| | [Configuration RxPathConfig](T_Ranorex_Core_Configuration_RxPathConfig.md) | A collection of configuration parameters for the [RxPath](T_Ranorex_Core_RxPath.md) class. |
| | [Configuration SpyConfig](T_Ranorex_Core_Configuration_SpyConfig.md) | A collection of configuration parameters for the Spy application. |
| | [Configuration SqlConnectorConfig](T_Ranorex_Core_Configuration_SqlConnectorConfig.md) | The configuration parameters for the [SqlDataConnector](../Ranorex.Core.Data/T_Ranorex_Core_Data_SqlDataConnector.md). |
| | [Configuration TestCasePropertyDialogConfig](T_Ranorex_Core_Configuration_TestCasePropertyDialogConfig.md) | A collection of configuration parameters for the TestCasePropertyDialog. |
| | [Configuration ToolsConfig](T_Ranorex_Core_Configuration_ToolsConfig.md) | A collection of configuration parameters that apply to all Ranorex tools. |
| | [Configuration ValidationConfig](T_Ranorex_Core_Configuration_ValidationConfig.md) | A collection of configuration parameters for [Validate](../Ranorex/T_Ranorex_Validate.md) operations. |
| | [Configuration VariableStoreEditorFormConfig](T_Ranorex_Core_Configuration_VariableStoreEditorFormConfig.md) | A collection of configuration parameters for the VariableStoreEditorForm. |
| | [ConsoleLogger](T_Ranorex_Core_ConsoleLogger.md) | The standard Ranorex console logger. |
| | [Constants](T_Ranorex_Core_Constants.md) | API to expose various Ranorex constants to test project code. |
| | [DefaultActionAttribute](T_Ranorex_Core_DefaultActionAttribute.md) | Specifies the default action of an adapter. |
| | [Descriptor](T_Ranorex_Core_Descriptor.md) | The base descriptor used by many classes in the core. |
| | [Distance DistanceConverter](T_Ranorex_Core_Distance_DistanceConverter.md) | Converts [Distance](T_Ranorex_Core_Distance.md) instances from and to [String](https://docs.microsoft.com/dotnet/api/system.string) instances. |
| | [Element](T_Ranorex_Core_Element.md) | Represents an UI item in the global UI tree. Instances of this class dynamically implement a Role and optional Capabilities, as well as numerous standard properties. |
| | [ElementEngine](T_Ranorex_Core_ElementEngine.md) | The ElementEngine is a singleton which controls element tree construction, element lifecycle, and manages all flavors and capabilities registered by the plugins. |
| | [ElementInfo](T_Ranorex_Core_ElementInfo.md) | Represents a container for a single captured element and some additional information. |
| | [ElementSnapshot](T_Ranorex_Core_ElementSnapshot.md) | Represents the container for a tree of element snapshots. |
| | [ExtensionMethods](T_Ranorex_Core_ExtensionMethods.md) | Provides common "extension" methods that are available in higher .NET Frameworks but not in the 2.0 Framework. |
| | [ExtensionMethods CastingEnumerable T ](T_Ranorex_Core_ExtensionMethods_CastingEnumerable_1.md) | Converts a non-generic [IEnumerable](https://docs.microsoft.com/dotnet/api/system.collections.ienumerable) instance to a generic [IEnumerable T ](https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1) by casting each element to T . |
| | [Flavor](T_Ranorex_Core_Flavor.md) | Represents a flavor. |
| | [FlavorElement](T_Ranorex_Core_FlavorElement.md) | A container for flavor-specific element data which handles the default element properties. |
| | [FlavorPlugin](T_Ranorex_Core_FlavorPlugin.md) | Represents a plugin which provides new flavors and capabilities. |
| | [Geometry](T_Ranorex_Core_Geometry.md) | Helper class for geometry related methods. |
| | [GlueRuleRegisteredEventArgs](T_Ranorex_Core_GlueRuleRegisteredEventArgs.md) | EventArgs for the GlueRuleRegistered event. |
| | [HostExtensions](T_Ranorex_Core_HostExtensions.md) | Provides extensions for the IHost interface. |
| | [IWebDriverExtensions](T_Ranorex_Core_IWebDriverExtensions.md) | Utility methods for IWebDriver |
| | [LineageGlueRule](T_Ranorex_Core_LineageGlueRule.md) | Represents a tree element creation rule. |
| | [MobileEndpointInfo](T_Ranorex_Core_MobileEndpointInfo.md) | Information object to define an WebDriver endpoint. |
| | [NullableBoolTypeConverter](T_Ranorex_Core_NullableBoolTypeConverter.md) | Converts from nullable [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean) to [String](https://docs.microsoft.com/dotnet/api/system.string) and vice versa. |
| | [OriginalDisplayNameAttribute](T_Ranorex_Core_OriginalDisplayNameAttribute.md) | Specifies the original display name for a class or member. |
| | [Plugin](T_Ranorex_Core_Plugin.md) | Represents a general plugin for the Ranorex Core architecture. |
| | [PluginLoadedEventArgs](T_Ranorex_Core_PluginLoadedEventArgs.md) | EventArgs for the PluginLoaded event. |
| | [PluginManager](T_Ranorex_Core_PluginManager.md) | The singleton which manages the Ranorex Core plugins. |
| | [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | Exception representing errors in the Ranorex core. |
| | [RemoteEndpointFactory](T_Ranorex_Core_RemoteEndpointFactory.md) | Factory to create and access endpoints. Examples Example to create and use WebDriver endpoints in code. [Copy](#) // Create endpoint management factory var fac = new RemoteEndpointFactory(); // Use existing endpoints var existing = fac.GetAll(); Report.Log(ReportLevel.Info, string .Format( "Endpoints: {0}" , existing.Count())); foreach ( var e in existing) { Report.Log(ReportLevel.Info, string .Format( "Name: {0}" , e.DisplayName)); } // Get WebDriver endpoints form the existing ones (no equivalent for mobile currently) var webDriverEndpoints = fac.GetAllWebDriverEndpoints(); Report.Log(ReportLevel.Info, string .Format( "There are '{0}' WebDriver endpoints" , webDriverEndpoints.Count())); // Create user process endpoint var ep = fac.CreateTransientWebDriverEndpoint( new WebDriverEndpointInfo( "tempEp" , "http://localhost:4444/wd/hub" )); var cfg = WebDriverConfiguration.FromJson( "{}" ); cfg.Name = "MyConfig1" ; cfg.Description = "Code sample Config" ; ep.ActivateConfiguration(cfg); ep.ConnectAsync() .ContinueWith(_ => ep.MakeCurrentHostAsync()) .Wait(); var b = ep.StartBrowser( "firefox" , "http://www.ranorex.com" ); Example to create and use Mobile endpoints in code. [Copy](#) // Create endpoint management factory var fac = new RemoteEndpointFactory(); // Create mobile endpoint in that way MobileEndpointInfo info = new MobileEndpointInfo( "ExampleEndpointName" , "Android" , "USB" , "4100331a96f1a000" ); // or MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Ios", "WLAN", "192.168.1.13"); // or MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Android", "Emulator", "emulator-5554"); var ep = fac.CreateMobileEndpoint(info); // Use it like other endpoints Host.MakeCurrentHost( "ExampleEndpointName" ); Host.Local.RunMobileApp( "ExampleEndpointName" , "ranorex.RxBrowser" , true ); |
| | [RemoteEndpointFactoryExtensions](T_Ranorex_Core_RemoteEndpointFactoryExtensions.md) | Extends [RemoteEndpointFactory](T_Ranorex_Core_RemoteEndpointFactory.md) with operations to handle WebDriver endpoints. |
| | [Role](T_Ranorex_Core_Role.md) | Roles are predefined capabilities. |
| | [RxPath](T_Ranorex_Core_RxPath.md) | Represents a RanoreXPath. |
| | [RxPath CostInfo](T_Ranorex_Core_RxPath_CostInfo.md) | Represents cost/scoring information for elements when creating RxPaths. |
| | [SimpleReportMetadata](T_Ranorex_Core_SimpleReportMetadata.md) | A simple implementation of the [IReportMetadata](T_Ranorex_Core_IReportMetadata.md) interface allowing an easy construction of report meta data. |
| | [TechnologyLimitation](T_Ranorex_Core_TechnologyLimitation.md) | Describes a limitation that a technology has encountered. |
| | [TechnologyLimitation Builder](T_Ranorex_Core_TechnologyLimitation_Builder.md) | Create TechnologyLimitation instances with a fluent API. |
| | [Util](T_Ranorex_Core_Util.md) | Provides common utility methods. |
| | [Util BaseContext](T_Ranorex_Core_Util_BaseContext.md) | A base implementation of the [IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable) interface. |
| | [Util CursorContext](T_Ranorex_Core_Util_CursorContext.md) | A context for setting and restoring the application's current cursor. |
| | [Util EnUsCultureContext](T_Ranorex_Core_Util_EnUsCultureContext.md) | Provides a context that temporarily switches the culture of the current thread to the "en-us" culture. |
| | [Util HideFormsContext](T_Ranorex_Core_Util_HideFormsContext.md) | A context for hiding and restoring all open forms of the application. |
| | [ValueConverter](T_Ranorex_Core_ValueConverter.md) | Supports converting strings to various types. |
| | [Watchdog](T_Ranorex_Core_Watchdog.md) | Provides a way to abort a thread after a specified timeout. |
| | [WebDriverConfiguration](T_Ranorex_Core_WebDriverConfiguration.md) | A web driver configuration object which represents the capabilities required by an WebDriver endpoint. |
| | [WebDriverEndpointInfo](T_Ranorex_Core_WebDriverEndpointInfo.md) | Information object to define an WebDriver endpoint. |
| | [XmlLogger](T_Ranorex_Core_XmlLogger.md) | The standard Ranorex XML-logger for 2.X projects. |

 Structures 
| | Structure | Description |
|---|---|---|
| | [Distance](T_Ranorex_Core_Distance.md) | Represents an proportional or fixed distance in pixels. |

 Interfaces 
| | Interface | Description |
|---|---|---|
| | [GlueRuleExecutionState](T_Ranorex_Core_GlueRuleExecutionState.md) | Represents the current state of glue rule execution. |
| | [IAdapter](T_Ranorex_Core_IAdapter.md) | The interface for all role and capability adapters. |
| | [IElement](T_Ranorex_Core_IElement.md) | Represents an UI item in the global UI tree. Instances of this class dynamically implement a Role and optional Capabilities, as well as numerous standard properties. |
| | [IHost](T_Ranorex_Core_IHost.md) | Represents a machine/device that provides UI elements that can be automated by Ranorex. |
| | [IPluginControl](T_Ranorex_Core_IPluginControl.md) | Plugins can implement this class to add their own user controls into the ranorex core system. The plugin controls will be added in the plugins pad in the UserInterface of Ranorex Studio. |
| | [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md) | An generic endpoint. |
| | [IReportLogger](T_Ranorex_Core_IReportLogger.md) | An interface which has to be implemented for custom loggers. |
| | [IReportMetadata](T_Ranorex_Core_IReportMetadata.md) | If implemented provides meta data for report generation. |
| | [ISelfHighlight](T_Ranorex_Core_ISelfHighlight.md) | FlavorElements implementing this interface will be treated as elements that know how they can highlight them self and thereby will not be highlighted by Ranorex's standard highlight mechanism. This is primarily required for elements that do not reside on the machine the test runner is executed on because in such cases special handling (e.g. network commands) are required. |
| | [IWebDriverEndpoint](T_Ranorex_Core_IWebDriverEndpoint.md) | An WebDriver endpoint |

 Delegates 
| | Delegate | Description |
|---|---|---|
| | [Configuration ConfigurationParam CheckValueHandler](T_Ranorex_Core_Configuration_ConfigurationParam_CheckValueHandler.md) | Checks whether the value is valid for this parameter and converts the value to a valid format if possible. |
| | [ExtensionMethods MapDelegate T, S ](T_Ranorex_Core_ExtensionMethods_MapDelegate_2.md) | A delegate representing a function which maps objects of type T to type S. |
| | [GlueRuleRegisteredEventHandler](T_Ranorex_Core_GlueRuleRegisteredEventHandler.md) | An event handler delegate for the GlueRuleRegistered event. |
| | [PluginLoadedEventHandler](T_Ranorex_Core_PluginLoadedEventHandler.md) | A delegate for the PluginLoaded event handler. |
| | [ValueFromStringDelegate](T_Ranorex_Core_ValueFromStringDelegate.md) | A custom handler for parsing values from strings. |
| | [ValueToStringDelegate](T_Ranorex_Core_ValueToStringDelegate.md) | A custom handler creating serialized strings from values. |

 Enumerations 
| | Enumeration | Description |
|---|---|---|
| | [CodeGenLanguage](T_Ranorex_Core_CodeGenLanguage.md) | Defines languages available for code generation. |
| | [Configuration RepositoryVariableDefaultAction](T_Ranorex_Core_Configuration_RepositoryVariableDefaultAction.md) | Denotes available actions to perform on repository variable when changing default value of recording variable. |
| | [EnsureVisibleBehaviorType](T_Ranorex_Core_EnsureVisibleBehaviorType.md) | Describes how [EnsureVisible ](M_Ranorex_Core_Element_EnsureVisible.md) calls are forwarded to a FlavorElement. |
| | [FindRefineMode](T_Ranorex_Core_FindRefineMode.md) | Mode for [GetChildLineageFromPoint(Point, FindRefineMode )](M_Ranorex_Core_FlavorElement_GetChildLineageFromPoint.md) search postprocessing. |
| | [LineageGlueRule Action](T_Ranorex_Core_LineageGlueRule_Action.md) | Specifies the action to be performed on source elements by applicable glue rules. |
| | [PathBuildMode](T_Ranorex_Core_PathBuildMode.md) | The method how RxPaths are built. |
| | [Role ScrollBarStyle](T_Ranorex_Core_Role_ScrollBarStyle.md) | The general style of a [ScrollBar](F_Ranorex_Core_Role_ScrollBar.md). |
| | [TechnologyLimitation LogToReportOption](T_Ranorex_Core_TechnologyLimitation_LogToReportOption.md) | Determines whether to log a limitation to the report. |
| | [UidFindResult](T_Ranorex_Core_UidFindResult.md) | Represents the result status after searching for a unique id. |

