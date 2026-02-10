# RemoteEndpointFactoryExtensions.CreateTransientWebDriverEndpoint Method

> **Summary:** Creates a new WebDriver endpoint. This endpoint exists for the current automation session and will not be persisted.


| | RemoteEndpointFactoryExtensionsCreateTransientWebDriverEndpoint Method |
|---|---|

 
> **Summary:** Creates a new WebDriver endpoint. This endpoint exists for the current automation session and will not be persisted.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IWebDriverEndpoint CreateTransientWebDriverEndpoint(
	this RemoteEndpointFactory factory,
	WebDriverEndpointInfo info
)<ExtensionAttribute>
Public Shared Function CreateTransientWebDriverEndpoint ( 
	factory As RemoteEndpointFactory,
	info As WebDriverEndpointInfo
) As IWebDriverEndpoint
```

 
#### Parameters
 factory Type: Ranorex.Core RemoteEndpointFactory 
 RemoteEndpointFactory instance. info Type: Ranorex.Core WebDriverEndpointInfo 
 Information object to define an endpoint. 
#### Return Value
 Type: IWebDriverEndpoint 
 New WebDriver endpoint. 
#### Usage Note
 In Visual Basic and C#, you can call this method as an instance method on any object of type RemoteEndpointFactory . When you use instance method syntax to call this method, omit the first parameter. For more information, see Extension Methods (Visual Basic) or Extension Methods (C# Programming Guide) . See Also 
#### Reference
 RemoteEndpointFactoryExtensions Class Ranorex.Core Namespace