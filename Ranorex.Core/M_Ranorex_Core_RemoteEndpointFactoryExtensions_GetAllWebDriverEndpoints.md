# RemoteEndpointFactoryExtensions.GetAllWebDriverEndpoints Method

> **Summary:** Gets all existing WebDriver endpoints.


| | RemoteEndpointFactoryExtensionsGetAllWebDriverEndpoints Method |
|---|---|

 
> **Summary:** Gets all existing WebDriver endpoints.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IEnumerable<IWebDriverEndpoint> GetAllWebDriverEndpoints(
	this RemoteEndpointFactory factory
)<ExtensionAttribute>
Public Shared Function GetAllWebDriverEndpoints ( 
	factory As RemoteEndpointFactory
) As IEnumerable(Of IWebDriverEndpoint)
```

 
#### Parameters
 factory Type: Ranorex.Core RemoteEndpointFactory 
 RemoteEndpointFactory instance. 
#### Return Value
 Type: IEnumerable IWebDriverEndpoint 
 All existing WebDriver endpoints. 
#### Usage Note
 In Visual Basic and C#, you can call this method as an instance method on any object of type RemoteEndpointFactory . When you use instance method syntax to call this method, omit the first parameter. For more information, see Extension Methods (Visual Basic) or Extension Methods (C# Programming Guide) . See Also 
#### Reference
 RemoteEndpointFactoryExtensions Class Ranorex.Core Namespace