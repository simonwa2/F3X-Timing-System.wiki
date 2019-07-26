# Summary

In Client mode the unit needs to connect to a wifi access point (hot spot).  The access point may be provided by a mobile phone, dedicated wifi router or home wifi.  Once connected to an access point, another device on the wifi network can be used to browse to the UniTimer web pages.

To facilitate easy switching between different access points, e.g between home router and mobile phone on the slope, UniTimer can be configured with the credentials for up to five access points.

To configure connections to access points:

## 1. UniTimer in AP mode.
UniTimer is set to AP mode.  A phone or other device is then connected to the UniTimer's wifi (UniTimerAP).  By browsing to the UniTimer Settings web page, the access points to be used can be set.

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

### 1.3 Restart in Client mode
* On UniTimer, navigate to the "Options" screen
* On the SSID row, press the yellow button to select the access point to be used from the list.
* Select "WIFI" to go to the Wifi setup screen
* Select Wifi Client and then "Save settings & restart"
* UniTimer will restart and connect to the selected access point

***

# Using the stored access points
Once access points have been added to the UniTimer configuration, you can switch between them if necessary:
* Go to the Options screen
* Select the SSID line.  The selection will rotate through the five stored SSIDs
* With the required access point selected, restart UniTimer.  It will then connect to that access point.

