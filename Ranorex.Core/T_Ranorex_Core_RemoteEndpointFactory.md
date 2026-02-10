# RemoteEndpointFactory Class

> **Summary:** Factory to create and access endpoints. Examples Example to create and use WebDriver endpoints in code. Copy// Create endpoint management factory var fac = new RemoteEndpointFactory(); // Use existing endpoints var existing = fac.GetAll(); Report.Log(ReportLevel.Info, string.Format("Endpoints: {0}", existing.Count())); foreach (var e in existing) { Report.Log(ReportLevel.Info, string.Format("Name: {0}", e.DisplayName)); } // Get WebDriver endpoints form the existing ones (no equivalent for mobile currently) var webDriverEndpoints = fac.GetAllWebDriverEndpoints(); Report.Log(ReportLevel.Info, string.Format("There are '{0}' WebDriver endpoints", webDriverEndpoints.Count())); // Create user process endpoint var ep = fac.CreateTransientWebDriverEndpoint(new WebDriverEndpointInfo("tempEp", "http://localhost:4444/wd/hub")); var cfg = WebDriverConfiguration.FromJson("{}"); cfg.Name = "MyConfig1"; cfg.Description = "Code sample Config"; ep.ActivateConfiguration(cfg); ep.ConnectAsync() .ContinueWith(_ => ep.MakeCurrentHostAsync()) .Wait(); var b = ep.StartBrowser("firefox", "http://www.ranorex.com"); Example to create and use Mobile endpoints in code. Copy// Create endpoint management factory var fac = new RemoteEndpointFactory(); // Create mobile endpoint in that way MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Android", "USB", "4100331a96f1a000"); // or MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Ios", "WLAN", "192.168.1.13"); // or MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Android", "Emulator", "emulator-5554"); var ep = fac.CreateMobileEndpoint(info); // Use it like other endpoints Host.MakeCurrentHost("ExampleEndpointName"); Host.Local.RunMobileApp("ExampleEndpointName", "ranorex.RxBrowser", true);


| | RemoteEndpointFactory Class |
|---|---|

 
> **Summary:** Factory to create and access endpoints. Examples Example to create and use WebDriver endpoints in code. [Copy](#) // Create endpoint management factory var fac = new RemoteEndpointFactory(); // Use existing endpoints var existing = fac.GetAll(); Report.Log(ReportLevel.Info, string .Format( "Endpoints: {0}" , existing.Count())); foreach ( var e in existing) { Report.Log(ReportLevel.Info, string .Format( "Name: {0}" , e.DisplayName)); } // Get WebDriver endpoints form the existing ones (no equivalent for mobile currently) var webDriverEndpoints = fac.GetAllWebDriverEndpoints(); Report.Log(ReportLevel.Info, string .Format( "There are '{0}' WebDriver endpoints" , webDriverEndpoints.Count())); // Create user process endpoint var ep = fac.CreateTransientWebDriverEndpoint( new WebDriverEndpointInfo( "tempEp" , "http://localhost:4444/wd/hub" )); var cfg = WebDriverConfiguration.FromJson( "{}" ); cfg.Name = "MyConfig1" ; cfg.Description = "Code sample Config" ; ep.ActivateConfiguration(cfg); ep.ConnectAsync() .ContinueWith(_ => ep.MakeCurrentHostAsync()) .Wait(); var b = ep.StartBrowser( "firefox" , "http://www.ranorex.com" ); Example to create and use Mobile endpoints in code. [Copy](#) // Create endpoint management factory var fac = new RemoteEndpointFactory(); // Create mobile endpoint in that way MobileEndpointInfo info = new MobileEndpointInfo( "ExampleEndpointName" , "Android" , "USB" , "4100331a96f1a000" ); // or MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Ios", "WLAN", "192.168.1.13"); // or MobileEndpointInfo info = new MobileEndpointInfo("ExampleEndpointName", "Android", "Emulator", "emulator-5554"); var ep = fac.CreateMobileEndpoint(info); // Use it like other endpoints Host.MakeCurrentHost( "ExampleEndpointName" ); Host.Local.RunMobileApp( "ExampleEndpointName" , "ranorex.RxBrowser" , true );
 Inheritance Hierarchy System Object 
 Ranorex.Core RemoteEndpointFactory 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class RemoteEndpointFactoryPublic NotInheritable Class RemoteEndpointFactory
```

 
The RemoteEndpointFactory type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [RemoteEndpointFactory](M_Ranorex_Core_RemoteEndpointFactory__ctor.md) | Initializes a new instance of the RemoteEndpointFactory class |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetAll](M_Ranorex_Core_RemoteEndpointFactory_GetAll.md) | Gets all existing endpoints. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Extension Methods 
| | Name | Description |
|---|---|---|
| | [CreateMobileEndpoint](M_Ranorex_Core_RemoteEndpointFactoryExtensions_CreateMobileEndpoint.md) | Creates a new Mobile endpoint. Override for session time endpoint with same name. Changes root to localhost if endpoint is root. (Defined by [RemoteEndpointFactoryExtensions](T_Ranorex_Core_RemoteEndpointFactoryExtensions.md).) |
| | [CreateTransientWebDriverEndpoint](M_Ranorex_Core_RemoteEndpointFactoryExtensions_CreateTransientWebDriverEndpoint.md) | Creates a new WebDriver endpoint. This endpoint exists for the current automation session and will not be persisted. (Defined by [RemoteEndpointFactoryExtensions](T_Ranorex_Core_RemoteEndpointFactoryExtensions.md).) |
| | [GetAllMobileEndpoints ](M_Ranorex_Core_RemoteEndpointFactoryExtensions_GetAllMobileEndpoints.md) | Overloaded. Gets all existing endpoints. (Defined by [RemoteEndpointFactoryExtensions](T_Ranorex_Core_RemoteEndpointFactoryExtensions.md).) |
| | [GetAllMobileEndpoints(String)](M_Ranorex_Core_RemoteEndpointFactoryExtensions_GetAllMobileEndpoints_1.md) | Overloaded. (Defined by [RemoteEndpointFactoryExtensions](T_Ranorex_Core_RemoteEndpointFactoryExtensions.md).) |
| | [GetAllWebDriverEndpoints](M_Ranorex_Core_RemoteEndpointFactoryExtensions_GetAllWebDriverEndpoints.md) | Gets all existing WebDriver endpoints. (Defined by [RemoteEndpointFactoryExtensions](T_Ranorex_Core_RemoteEndpointFactoryExtensions.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace