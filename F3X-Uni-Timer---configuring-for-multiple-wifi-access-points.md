# Summary
Version 1.0.3 introduces a new way to configure UniTimer wifi in Normal mode

In Normal mode the unit needs to connect to a wifi access point (hot spot).  The access point may be provided by a mobile phone, dedicated wifi router or home wifi.  Once connected to an access point, another device on the wifi network can be used to browse to the UniTimer web pages.

To facilitate easy switching between different access points, e.g between home router and mobile phone on the slope, UniTimer can be configured with the credentials for up to five access points.

To configure connections to access points, two methods can be used:

## 1. UniTimer in AP mode.
UniTimer is set to AP mode.  A phone or other device is then connected to the UniTimer's wifi (UniTimerAP).  By browsing to the UniTimer Settings web page, the access points to be used can be set.

## 2. UniTimer in Normal mode.
UniTimer is set to Normal mode and attempts to connect to an access point.  Unless the access point has already been configured in UniTimer, the unit will fail to connect.  It can then be placed into wifi configuration mode which starts a special form of AP mode.  From there, the access point can be selected and the password entered.  The unit will then connect to the access point and a browser can be used to then acecss the Settings page.

***

# Detailed Steps

## 1. UniTimer in AP mode
### 1.1 Select AP Mode
* Start UniTimer
* Press and hold the green button.  UniTimer will bypass wifi and bluetooth startup processes.
* Navigate to the Options screen
* Select "WiFi" to go to the WiFi page
* Select "WiFi AP" and then "Save settings & restart"
* UniTimer will restart in AP mode

### 1.2 Add access point credentials
* Using a mobile phone or other wifi device, set the wifi to connect to the UniTimer access point "UniTimerAP".  Note that it may take a while for the access point to be visible in the list of available wifi access points.
* Once connected, use a web browser and connect to the UniTimer IP address: 192.168.4.1
* From the opening web page select "System Settings"
* On the settings page:
  * Enter the SSID and password for the first access point to be used.  Then press "Submit"
  * Repeat for up to four more access points

### 1.3 Restart in Normal mode
* On UniTimer, navigate to the "Options" screen
* On the SSID row, press the yellow button to select the access point to be used from the list.
* Select "WIFI" to go to the Wifi setup screen
* Select Wifi Normal and then "Save settings & restart"
* UniTimer will restart and connect to the selected access point

***

## 2. UniTimer in Normal mode
### 2.1 Select Normal Mode
* Start UniTimer
* Press and hold the green button.  UniTimer will bypass wifi and bluetooth startup processes.
* Navigate to the Options screen
* Select "WiFi" to go to the WiFi page
* Select "WiFi Normal" and then "Save settings & restart"
* UniTimer will restart in Normal mode

### 2.2 Use Configuration Manager
* when UniTimer restarts it will try to connect to an access point, eventually timing out
* you will be give the options of:
* Green button to ignore and proceed without wifi
* Red button to go to configuration manager.  Selet this option.
* UniTimer will start an access point called UniTimerConfig
* Using a mobile phone or other wifi device, set the wifi to connect to the UniTimer access point "UniTimerConfig".  Note that it may take a while for the access point to be visible in the list of available wifi access points.
* Once connected, your device should present you with the option to "sign in to the network".  Select this.
* Your device will open a web page with four buttons:
  * Configure WiFi
  * Configure WiFi (no Scan)
  * Info
  * Reset
* You now have two options:
  * If the device you are using is not your access point:
    * Select "Configure WiFi:.  You will be presented with a list of available access points
    * Select the active access point to use and enter the password.
    * Select "Ok"
    * UniTimer will then connect to the access point
  * if the device you are using is also to be the access point:
    * Select Configure WiFi (no Scan).
    * Enter the SSID and password of the device's access point
    * Select "OK"
    * UniTimer will then attempt to connect to the access point
    * Quickly turn on the device access point

### 2.3 Add Access point credentials
* Once connected, use a web browser and connect to the IP address allocated to UniTimer.  This is shown on the UniTimer screen
* From the opening web page select "System Settings"
* On the settings page:
  * Enter the SSID and password for the first access point to be used.  Then press "Submit"
  * Repeat for up to four more access points

### 2.4 Restart in Normal mode with the access point selected
* On UniTimer, navigate to the "Options" screen
* On the SSID row, press the yellow button to select the access point to be used from the list.
* Restart UniTimer and it will connect to the selected access point


***

# Using the stored access points
Once access points have been added to the UniTimer configuration, you can switch between them if necessary:
* Go to the Options screen
* Select the SSID line.  The selection will rotate through the five stored SSIDs
* With the required access point selected, restart UniTimer.  It will then connect to that access point.

