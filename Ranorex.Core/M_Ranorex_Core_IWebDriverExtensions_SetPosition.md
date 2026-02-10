# IWebDriverExtensions.SetPosition Method

> **Summary:** Sets the position for the browser window associated with this driver instance.


| | IWebDriverExtensionsSetPosition Method |
|---|---|

 
> **Summary:** Sets the position for the browser window associated with this driver instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void SetPosition(
	this IWebDriver driver,
	Point position
)<ExtensionAttribute>
Public Shared Sub SetPosition ( 
	driver As IWebDriver,
	position As Point
)
```

 
#### Parameters
 driver Type: IWebDriver 
 The driver instance position Type: System.Drawing Point 
 The position of the top left browser corner in pixels. 
#### Usage Note
 In Visual Basic and C#, you can call this method as an instance method on any object of type IWebDriver . When you use instance method syntax to call this method, omit the first parameter. For more information, see Extension Methods (Visual Basic) or Extension Methods (C# Programming Guide) . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | if driver is **null** |

 Remarks This method is not supported by all browsers and/or selenium vendors/versions. See Also 
#### Reference
 IWebDriverExtensions Class Ranorex.Core Namespace