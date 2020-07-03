# Launcher

The Launcher capability protocol serves to define the methods required for normalizing the launching of apps. It allows for in-built support for certain common launch types (deep-linking to YouTube, Netflix, Hulu, browser, etc) as well as by (platform-specific) app id.

## Methods

launcher.**launchApp** (_appId_)

Launch an application on the device.
On success, the success event/callback will be fired with the arguments (launchSession)

*   launchSession: LaunchSession

##### Related capabilities:

*   `Launcher.App`

##### Parameters:

*   appId (string) – ID of the application

##### Returns:

[Command](/apis/1-3-1/cordova/Command)

launcher.**closeApp** (_appId_)

Close an application on the device.

##### Related capabilities:

*   `Launcher.App.Close`

##### Parameters:

*   appId <span class="param-detail-type">(string)</span>

##### Returns:

[Command](/apis/1-3-1/cordova/Command)

