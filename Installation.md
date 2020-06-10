<!-- 
NOTE TO EDITORS

Please do not blindly modify this page. Corrections are always welcome, but when adding new platforms or instructions please contact the Spacearr team first by posting on our forum or opening a Github issue to discuss the change first.

NOTE TO EDITORS
-->

On this page you can find instructions for installing Spacearr on various platforms.

Some of these instructions have been created or maintained by users from those specific platforms. The Spacearr team only maintains packages for Windows, UWP and Android.

Table of Contents:
* [Pusher](#pusher)
* [Windows Service](#windows-service)
* [Worker Service Windows](#worker-service-Windows)
* [UWP](#uwp)
* [Android](#android)

### Pusher ###

* Create an account on [Pusher](https://dashboard.pusher.com/accounts/sign_up), then create a `Channels app`. Go to the "Keys" page for that app, and make a note of your `app_id`, `key`, `secret` and `cluster`.

### Windows Service ###

* Download the desired [release](https://github.com/tmathura/Spacearr/releases).
* Run `Spacearr.Windows.Service-x86-1.0.0.x.msi`.
* Follow the installation process and fill in the settings as prompted (the [Pusher settings](#pusher) was created above).

`Spacearr Windows Service` is now installed as a service set to auto start, check that it is running by opening the Services tab in Task Manager. If it is not running, find `Spacearr Windows Service`, right click and choose "Start".

You will need a new [Pusher](https://pusher.com/) setting for each computer that you are installing the service on.

### Worker Service Windows ###

* Download the desired [release](https://github.com/tmathura/Spacearr/releases).
* Run `Spacearr.WorkerService.Windows-x86-1.0.0.x.msi`.
* Follow the installation process and fill in the settings as prompted (the [Pusher settings](#pusher) was created above).

`Spacearr Worker Service Windows` is now installed as a service set to auto start, check that it is running by opening the Services tab in Task Manager. If it is not running, find `Spacearr Worker Service Windows`, right click and choose "Start".

You will need a new [Pusher](https://pusher.com/) setting for each computer that you are installing the service on.

### UWP ###

* Download the desired [release](https://github.com/tmathura/Spacearr/releases).
* Extract the `Spacearr.UWP.v1.0.0.x.zip` file into your target directory.
* In the extracted folder open `Add-AppDevPackage.ps1` with `Windows Powershell`.
* Follow the instructions from `Windows Powershell`

### Android ###

* Download the desired [release](https://github.com/tmathura/Spacearr/releases).
* Before installing, make sure you can install apps from `Unknown Sources`.
> Go to Menu > Settings > Security > and check `Unknown Sources` to allow your phone to install apps from sources other than the Google Play Store.
* Install the `com.Spacearr.Android-Signed-1.0.0.123.apk` file onto your desired Android phone.
