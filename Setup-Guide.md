# Help #
* [[Common Problems]]
* [[FAQ]]

# Settings #

## Worker Service Windows

To change the service settings, navigate to the application installation directory. Then alter the `appsettings.json` file as desired, when done restart the service by opening the Services tab in Task Manager and find `Spacearr Worker Service Windows`, right click and choose "Restart".

### Config Settings

#### Send Low Space Notification

This setting is a boolean value used to determine to send low hard disk space notifications.

#### Low Space GB Value

This setting is a number value to determine what is the low hard disk space to send notifications.

#### Low Space Notification Interval

This setting is a number value to determine how often to send the notifications. This is in minutes.

#### Pusher App Id

This setting is from [Pusher](https://pusher.com/) when [creating an account](https://dashboard.pusher.com/accounts/sign_up) and creating a `Channels app`. You get it by going to the "Keys" page for that app, and it is the `app_id`.

#### Pusher Key

This setting is from [Pusher](https://pusher.com/) when [creating an account](https://dashboard.pusher.com/accounts/sign_up) and creating a `Channels app`. You get it by going to the "Keys" page for that app, and it is the `key`.

#### Pusher Secret

This setting is from [Pusher](https://pusher.com/) when [creating an account](https://dashboard.pusher.com/accounts/sign_up) and creating a `Channels app`. You get it by going to the "Keys" page for that app, and it is the `secret`.

#### Pusher Cluster

This setting is from [Pusher](https://pusher.com/) when [creating an account](https://dashboard.pusher.com/accounts/sign_up) and creating a `Channels app`. You get it by going to the "Keys" page for that app, and it is the `cluster`.

## Worker Service Windows (Updater)

To change the updater service settings, navigate to the application installation directory. Then alter the `appsettings.json` file as desired, when done restart the service by opening the Services tab in Task Manager and find `Spacearr Worker Service Windows Updater`, right click and choose "Restart".

### Config Settings

#### Auto Update App

This setting is a boolean value used to determine if the Windows app should auto update.

#### Update App Interval

This setting is a number value to determine how often to check for updates. This is in minutes.

## Android

To change the Android app settings, click on the [[images/hamburger_menu_android.png]] _hamburger menu_ to see the below `Settings`.

[[images/settings_link_android.png]]

This will navigate you to the `Settings` screen.

[[images/settings_screen_android.png]]

To add a new setting click on the [[images/add_button_android.png]] _add button_ to see the below `New Setting` screen.

[[images/new_setting_android.png]]

When done entering the setting, press the [[images/save_button_android.png]] _save button_ to save or press back to cancel the setting.

You will need to add a `New Setting` for each computer which will have its own [Pusher](https://pusher.com/) setting.

## UWP

To change the UWP app settings, click on the [[images/hamburger_menu_uwp.png]] _hamburger menu_ to see the below `Settings`.

[[images/settings_link_uwp.png]]

This will navigate you to the `Settings` screen.

[[images/settings_screen_uwp.png]]

To add a new setting click on the [[images/add_button_uwp.png]] _add button_ to see the below `New Setting` screen.

[[images/new_setting_uwp.png]]

When done entering the setting, press the [[images/save_button_uwp.png]] _save button_ to save or press back to cancel the setting.

You will need to add a `New Setting` for each computer which will have its own [Pusher](https://pusher.com/) setting.