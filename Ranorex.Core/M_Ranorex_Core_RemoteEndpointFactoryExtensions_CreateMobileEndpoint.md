# RemoteEndpointFactoryExtensions.CreateMobileEndpoint Method

> **Summary:** Creates a new Mobile endpoint. Override for session time endpoint with same name. Changes root to localhost if endpoint is root.


| | RemoteEndpointFactoryExtensionsCreateMobileEndpoint Method |
|---|---|

 
> **Summary:** Creates a new Mobile endpoint. Override for session time endpoint with same name. Changes root to localhost if endpoint is root.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IRemoteEndpoint CreateMobileEndpoint(
	this RemoteEndpointFactory factory,
	MobileEndpointInfo info
)<ExtensionAttribute>
Public Shared Function CreateMobileEndpoint ( 
	factory As RemoteEndpointFactory,
	info As MobileEndpointInfo
) As IRemoteEndpoint
```

 
#### Parameters
 factory Type: Ranorex.Core RemoteEndpointFactory 
 RemoteEndpointFactory instance. info Type: Ranorex.Core MobileEndpointInfo 
 Information object to define an endpoint. 
#### Return Value
 Type: IRemoteEndpoint 
 New Mobile endpoint. 
#### Usage Note
 In Visual Basic and C#, you can call this method as an instance method on any object of type RemoteEndpointFactory . When you use instance method syntax to call this method, omit the first parameter. For more information, see Extension Methods (Visual Basic) or Extension Methods (C# Programming Guide) . See Also 
#### Reference
 RemoteEndpointFactoryExtensions Class Ranorex.Core Namespace