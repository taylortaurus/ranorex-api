# CommandLine Class

> **Summary:** Represents command line arguments passed to an application.


| | CommandLine Class |
|---|---|

 
> **Summary:** Represents command line arguments passed to an application.
 Inheritance Hierarchy System Object 
 Ranorex.Core CommandLine 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class CommandLinePublic Class CommandLine
```

 
The CommandLine type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [CommandLine](M_Ranorex_Core_CommandLine__ctor.md) | Creates a new CommandLine , parsing the specified command line argument string. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Arguments](P_Ranorex_Core_CommandLine_Arguments.md) | A list of non-parameter command line arguments. |
| | [EnvironmentCommandLine](P_Ranorex_Core_CommandLine_EnvironmentCommandLine.md) | Gets a command line instance for the [Environment](https://docs.microsoft.com/dotnet/api/system.environment).[CommandLine](https://docs.microsoft.com/dotnet/api/system.environment.commandline#System_Environment_CommandLine). |
| | [ParameterLists](P_Ranorex_Core_CommandLine_ParameterLists.md) | A dictionary of lists of command line parameters. For example, the command line /include:a /include:b would result in the dictionary ["include" -> "a", "b"] |
| | [Parameters](P_Ranorex_Core_CommandLine_Parameters.md) | A name-value dictionary of command line parameters. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_CommandLine_ToString.md) | Converts back to a command line string. Arguments are listed before parameters. Both sorted alphabetically to always produce deterministic result. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace