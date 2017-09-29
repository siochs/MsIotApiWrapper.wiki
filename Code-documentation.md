# MsIotApiWrapper

<table>
<tbody>
<tr>
<td><a href="#appxpackage">AppxPackage</a></td>
<td><a href="#httpmethod">HttpMethod</a></td>
</tr>
<tr>
<td><a href="#msiotapiwrapper">MsIotApiWrapper</a></td>
</tr>
</tbody>
</table>


## AppxPackage

Represents a basic description of an installed package on the target.

### CanUninstall

The package property if it is uninstallable.

### PackageFullName

The package full name like IoTCoreDefaultApp_1.0.1702.21000_arm__1w720vyc4ccym.

### PackageName

The package name like IoTCoreDefaultApp.

### PackageRelativeId

The package relative ID like IoTCoreDefaultApp_1w720vyc4ccym!App.


## HttpMethod

Represents an enumeration of the available HTTP-Request methods.

### DELETE

DELETE method

### GET

GET method.

### POST

POST method.


## MsIotApiWrapper

Provides procedures to remotely control an endpoint running a ms-iot REST service.

### Constructor(targetIpAddress, targetUserName, targetPassword, successTestTimeoutMinutes)

Initializes a new instance of the <a href="#msiotapiwrapper">MsIotApiWrapper</a> class.

| Name | Description |
| ---- | ----------- |
| targetIpAddress | *System.String*<br>The IP address of the target. |
| targetUserName | *System.String*<br>The username to access the API. |
| targetPassword | *System.String*<br>The password to access the API. |
| successTestTimeoutMinutes | *System.Byte*<br>The timespan in minutes which is allowed to pass until a time consuming operation (like sideloading) times out. |

### Constructor(targetIpAddress, targetUserName, targetPassword, httpMessageHandler, successTestTimeoutMinutes)

Initializes a new instance of the <a href="#msiotapiwrapper">MsIotApiWrapper</a> class.

| Name | Description |
| ---- | ----------- |
| targetIpAddress | *System.String*<br>The IP address of the target. |
| targetUserName | *System.String*<br>The username to access the API. |
| targetPassword | *System.String*<br>The password to access the API. |
| httpMessageHandler | *System.Net.Http.HttpMessageHandler*<br>The HttpMessageHandler which shall be used for transporting the REST API Calls. You may use a mock handler for unit testing. |
| successTestTimeoutMinutes | *System.Byte*<br>The timespan in minutes which is allowed to pass until a time consuming operation (like sideloading) times out. |

### Constructor(targetIpAddress, targetUserName, targetPassword, httpMessageHandler)

Initializes a new instance of the <a href="#msiotapiwrapper">MsIotApiWrapper</a> class.

| Name | Description |
| ---- | ----------- |
| targetIpAddress | *System.String*<br>The IP address of the target. |
| targetUserName | *System.String*<br>The username to access the API. |
| targetPassword | *System.String*<br>The password to access the API. |
| httpMessageHandler | *System.Net.Http.HttpMessageHandler*<br>The HttpMessageHandler which shall be used for transporting the REST API Calls. You may use a mock handler for unit testing. |

### Constructor(targetIpAddress, targetUserName, targetPassword)

Initializes a new instance of the <a href="#msiotapiwrapper">MsIotApiWrapper</a> class.

| Name | Description |
| ---- | ----------- |
| targetIpAddress | *System.String*<br>The IP address of the target. |
| targetUserName | *System.String*<br>The username to access the API. |
| targetPassword | *System.String*<br>The password to access the API. |

### AuthenticatedApiRequestAsync(apiUri, httpMethod, keepAlive, content)

Submits a HTTP request to the API endpoint.

#### Remarks

The client tries HTTP-Basic-Auth credentials which were supplied when creating an instance of this class.

| Name | Description |
| ---- | ----------- |
| apiUri | *System.String*<br>The endpoint URL. |
| httpMethod | *MsIotApiWrapper.HttpMethod*<br>The <a href="#httpmethod">HttpMethod</a> |
| keepAlive | *System.Boolean*<br>Close connection after the request was dispatched. |
| content | *System.Object*<br>The content which may be submitted by a POST request. |

#### Returns

Returns the <a href="#system.net.http.httpresponsemessage">System.Net.Http.HttpResponseMessage</a>

### GetInstalledApps

The synchronous version of <a href="#msiotapiwrapper.getinstalledappsasync">MsIotApiWrapper.GetInstalledAppsAsync</a>

### GetInstalledAppsAsync

Gets a list of the installed packages on the target asynchronously.

#### Returns

Returns a List of installed <a href="#appxpackage">AppxPackage</a>s

*System.Exception:* The installed packages could not be queried.

### RebootTarget

The synchronous version of <a href="#msiotapiwrapper.reboottargetasync">MsIotApiWrapper.RebootTargetAsync</a>

### RebootTargetAsync

Requests the target to reboot asynchronously.

### RemoveAppxPackageFromTarget(MsIotApiWrapper.AppxPackage)

The synchronous version of <a href="#msiotapiwrapper.removeappxpackagefromtargetasync(msiotapiwrapper.appxpackage)">MsIotApiWrapper.RemoveAppxPackageFromTargetAsync(MsIotApiWrapper.AppxPackage)</a>

### RemoveAppxPackageFromTargetAsync(appxPackage)

Removes a package from the target asynchronously.

| Name | Description |
| ---- | ----------- |
| appxPackage | *MsIotApiWrapper.AppxPackage*<br>The package to remove. |

*System.Exception:* The provided package is marked as uninstallable.

### SetDefaultStartupApp(MsIotApiWrapper.AppxPackage)

The synchronous version of <a href="#msiotapiwrapper.setdefaultstartupappasync(msiotapiwrapper.appxpackage)">MsIotApiWrapper.SetDefaultStartupAppAsync(MsIotApiWrapper.AppxPackage)</a>

### SetDefaultStartupAppAsync(app)

Sets the default startup app asynchronously.

| Name | Description |
| ---- | ----------- |
| app | *MsIotApiWrapper.AppxPackage*<br>The package that shall run on the device's startup |

#### Remarks

This operation occurs in two steps: 1) Setting the app via the app's name and verification if the app was set as startup app.

*System.Exception:* The startup setting could not be verified, but it maybe functional.

*System.Exception:* The server response could not be parsed, but maybe the request was successful.

### SideloadAppxPackage(System.String)

The synchronous version of <a href="#msiotapiwrapper.sideloadappxpackageasync(system.string)">MsIotApiWrapper.SideloadAppxPackageAsync(System.String)</a>

### SideloadAppxPackageAsync(filePath)

Sideloads an .appx file on the target asynchronously. The operation times out after <a href="#msiotapiwrapper.sideloadsuccesstimeoutmillisecs">MsIotApiWrapper.SideloadSuccessTimeoutMillisecs</a> milliseconds.

| Name | Description |
| ---- | ----------- |
| filePath | *System.String*<br>Path to the .appx file. |

*System.Exception:* The uploaded file was not accepted as being installable.

*System.Exception:* The uploaded file could not be installed.

### SideloadSuccessPollIntervalMillisecs

Gets or sets the interval between polls for 200 when a method is waiting for the REST API to return from 204 -> 200

### SideloadSuccessTimeoutMillisecs

Gets or sets the timespan in milliseconds which is allowed to pass until the REST API returns from 204 -> 200

### TestSideloadSuccessAsync

Tests if the package sideload was successful asynchronously.

#### Remarks

The ms-iot api returns HTTP 204 as long as the installation progresses. Polling for HTTP 200 ensures successfull installation. The test times out after <a href="#msiotapiwrapper.sideloadsuccesstimeoutmillisecs">MsIotApiWrapper.SideloadSuccessTimeoutMillisecs</a> milliseconds. The poll interval can be set via <a href="#msiotapiwrapper.sideloadsuccesspollintervalmillisecs">MsIotApiWrapper.SideloadSuccessPollIntervalMillisecs</a>.

*System.Exception:* The test timed out and the installation success could not be verified.
