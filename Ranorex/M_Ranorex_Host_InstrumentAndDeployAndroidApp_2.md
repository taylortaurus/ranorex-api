# Host.InstrumentAndDeployAndroidApp Method (String, String, Boolean, Host.DeploymentModes, Duration, Boolean, Boolean)

> **Summary:** Can be invoked to instrument/deploy an Android app to a configured device.


| | HostInstrumentAndDeployAndroidApp Method (String, String, Boolean, HostDeploymentModes, Duration, Boolean, Boolean) |
|---|---|

 
> **Summary:** Can be invoked to instrument/deploy an Android app to a configured device.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void InstrumentAndDeployAndroidApp(
	string deviceName,
	string sourceApkFilePath,
	bool instrument,
	HostDeploymentModes deployMode,
	Duration timeout,
	bool treeSimplification,
	bool fullImageComparison
)Public Sub InstrumentAndDeployAndroidApp ( 
	deviceName As String,
	sourceApkFilePath As String,
	instrument As Boolean,
	deployMode As HostDeploymentModes,
	timeout As Duration,
	treeSimplification As Boolean,
	fullImageComparison As Boolean
)
```

 
#### Parameters
 deviceName Type: System String 
 The display name of the device on that the app shall be deployed sourceApkFilePath Type: System String 
 File path to the android application that shall be instrumented/deployed (*.apk) instrument Type: System Boolean 
 If set to true Ranorex will instrument the application prior to deployment. If set to false Ranorex assumes the APK file is instrumented already. The application will simply be deployed to the device. If this parameter is set to false but the *.apk file you try to deploy is not instrumented Ranorex will not be able to communicate with the device correctly. deployMode Type: Ranorex Host DeploymentModes 
 States how the deployment shall be done. Possible modes are NoDeploy, WiFi and USB. If NoDeploy is passed no deployment will be done (just instrument the APK file). The instrumented file then can be found in [Drive]:\Users\[UserName]\Documents\Ranorex\InstrumentedApk\[APKName]-instrumented.apk. When WiFi is selected the apk file will be deployed over your wireless network (RanorexService needs to be installed). When Usb is selected the app will be deployed over USB cable to your connected device (deployment can be done without installed device service; but for automation the service is still required!). When Auto is selected the app will be deployed using the mode that was used to add the device. timeout Type: Ranorex Duration 
 After the specified timeout the operation aborts (timeout can happen when no connection can be established, instrumentation fails...). Depending on the size of your app, instrumentation and deployment can take quite some time. Instrumentation and deployment on low spec PCs can take up to about 10 minutes. treeSimplification Type: System Boolean 
 When set to false no post processing of the UI-Tree takes place. This results in a larger UI-Tree which could be useful for automating 3rd party Android controls. (See: https://www.ranorex.com/help/latest/android-testing#AndroidTesting-FICandtreesimplification) fullImageComparison Type: System Boolean 
 When set to true more robust image comparison is used to determine resource id's for images. This option decreases startup performance. (See: https://www.ranorex.com/help/latest/android-testing#AndroidTesting-FICandtreesimplification) See Also 
#### Reference
 Host Class InstrumentAndDeployAndroidApp Overload Ranorex Namespace