# Ranorex.Core.Remoting.Data Namespace

> **Summary:** Provides data transfer objects for communication with remote/mobile elements.


| | Ranorex.Core.Remoting.Data Namespace |
|---|---|

 
> **Summary:** Provides data transfer objects for communication with remote/mobile elements.
 Classes 
| | Class | Description |
|---|---|---|
| | [AndroidDeviceInfo](T_Ranorex_Core_Remoting_Data_AndroidDeviceInfo.md) | Holds android device system information. |
| | [Contact](T_Ranorex_Core_Remoting_Data_Contact.md) | Data object for phone contacts. |
| | [ContactCollection](T_Ranorex_Core_Remoting_Data_ContactCollection.md) | Collection of contact data. |
| | [DeviceInfo](T_Ranorex_Core_Remoting_Data_DeviceInfo.md) | Abstract base class for the Device information data structures. Is here to defined some base helper methods and enable casting from a common info object to the derived objects. This class is intended for Ranorex internal usage. |
| | [IosDeviceInfo](T_Ranorex_Core_Remoting_Data_IosDeviceInfo.md) | DataStucture that holds all iOS device infos. If no infos could be fetched (e.g. when the RxDeviceInfos library is not linked to the application under test) from the device, the corresponding property will be set to a default value. The default value for bool properties is false. The default value for string is null. The default value for numeric types is -1. Please note that he iOS simulator will deliver values for device infos but their values will be based on hardware specifications of the simulator host system. For more information how the get valid device infos from an iOS device or simulator see. |
| | [PhoneCall](T_Ranorex_Core_Remoting_Data_PhoneCall.md) | Data object for phone calls. |
| | [PhoneCallCollection](T_Ranorex_Core_Remoting_Data_PhoneCallCollection.md) | Collection of multiple phone calls. |
| | [Sms](T_Ranorex_Core_Remoting_Data_Sms.md) | Data object for SMS information. |
| | [SmsCollection](T_Ranorex_Core_Remoting_Data_SmsCollection.md) | Collection of SMS. |

