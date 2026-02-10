# IosDeviceInfo Class

> **Summary:** DataStucture that holds all iOS device infos. If no infos could be fetched (e.g. when the RxDeviceInfos library is not linked to the application under test) from the device, the corresponding property will be set to a default value. The default value for bool properties is false. The default value for string is null. The default value for numeric types is -1. Please note that he iOS simulator will deliver values for device infos but their values will be based on hardware specifications of the simulator host system. For more information how the get valid device infos from an iOS device or simulator see.


| | IosDeviceInfo Class |
|---|---|

 
> **Summary:** DataStucture that holds all iOS device infos. If no infos could be fetched (e.g. when the RxDeviceInfos library is not linked to the application under test) from the device, the corresponding property will be set to a default value. The default value for bool properties is false. The default value for string is null. The default value for numeric types is -1. Please note that he iOS simulator will deliver values for device infos but their values will be based on hardware specifications of the simulator host system. For more information how the get valid device infos from an iOS device or simulator see.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Remoting.Data DeviceInfo 
 Ranorex.Core.Remoting.Data IosDeviceInfo 
 Namespace: Ranorex.Core.Remoting.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class IosDeviceInfo : DeviceInfoPublic Class IosDeviceInfo
	Inherits DeviceInfo
```

 
The IosDeviceInfo type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [IosDeviceInfo](M_Ranorex_Core_Remoting_Data_IosDeviceInfo__ctor.md) | Initializes a new instance of the IosDeviceInfo class |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AccessoryInfo](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_AccessoryInfo.md) | Information about attached accessories if there are any. |
| | [ActiveMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_ActiveMemory.md) | Memory used by running apps. |
| | [AvailableMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_AvailableMemory.md) | Available memory in MB. |
| | [BatteryLevel](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_BatteryLevel.md) | Battery level ranging from 0.0 to 1.0 (0% - 100%). |
| | [BatteryLevelInfo](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_BatteryLevelInfo.md) | Battery load status in percent and status of battery (charing, plugged in, ...) |
| | [BusFrequency](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_BusFrequency.md) | Bus frequency in MHz. |
| | [CarrierIosCountryCode](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CarrierIosCountryCode.md) | Carrier ISO country code. |
| | [CarrierMobileCountryCode](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CarrierMobileCountryCode.md) | Carrier country code. |
| | [CarrierMobileNetworkCode](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CarrierMobileNetworkCode.md) | Carrier mobile network code. |
| | [CarrierName](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CarrierName.md) | Name of the carrier. |
| | [CellAddress](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CellAddress.md) | Cell address of the device. Works only with valid SIM information. |
| | [CpuFrequency](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CpuFrequency.md) | CPU frequency in MHz. |
| | [CpuUsage](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_CpuUsage.md) | Current CPU usage when fetching the device information. |
| | [DeviceSpecifier](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_DeviceSpecifier.md) | Device name e.g. 'iPad Standard'. |
| | [DiskSpace](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_DiskSpace.md) | Total disk space in MB. |
| | [FreeDiskSpace](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_FreeDiskSpace.md) | Free disk space in MB. |
| | [FreeMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_FreeMemory.md) | Free system memory in MB. |
| | [InactiveMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_InactiveMemory.md) | Memory recently used by apps but not freed yet. |
| | [IpAddress](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_IpAddress.md) | IP Address of the device. |
| | [IsMirroringSupported](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_IsMirroringSupported.md) | Bool indicating if the device supports mirroring. |
| | [IsRetina](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_IsRetina.md) | Boolean indicating if the given device has a retina display. |
| | [NetworkBytesReceived](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_NetworkBytesReceived.md) | Number of bytes received over the network adapter. |
| | [NetworkBytesSent](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_NetworkBytesSent.md) | Number of bytes sent over the network adapter. |
| | [ProcessorInfo](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_ProcessorInfo.md) | General CPU information. |
| | [PurgableMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_PurgableMemory.md) | Memory that can be freed. |
| | [ReadingLocaleDescription](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_ReadingLocaleDescription.md) | Device display language extended description e.g. 'en English (United States)' |
| | [ReadingLocaleLanguage](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_ReadingLocaleLanguage.md) | Device display language e.g. 'en'. |
| | [ScreenBrightness](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_ScreenBrightness.md) | Value indicating the screen brightness with range 0.0 - 1.0 (0 - 100%). |
| | [ScreenScale](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_ScreenScale.md) | Scale factor of the display. |
| | [SystemUpTime](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_SystemUpTime.md) | Time since the device or simulator host system is up and running. |
| | [TotalMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_TotalMemory.md) | Total system memory in MB. |
| | [UsedMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_UsedMemory.md) | Used system memory in MB. |
| | [WiredMemory](P_Ranorex_Core_Remoting_Data_IosDeviceInfo_WiredMemory.md) | Memory used by the OS. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Remoting_Data_DeviceInfo_ToString.md) | Serialized all attributes into a readable string of key value pairs. (Inherited from [DeviceInfo](T_Ranorex_Core_Remoting_Data_DeviceInfo.md).) |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [NotAvailable](F_Ranorex_Core_Remoting_Data_IosDeviceInfo_NotAvailable.md) | Constant for not available device information. |

 Top Remarks Note that the information that can be retrieved can vary depending on device and iOS version. See Also 
#### Reference
 Ranorex.Core.Remoting.Data Namespace