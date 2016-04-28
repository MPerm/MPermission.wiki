### Objective
MPermission is a tool that analyzes appropriate usage of permissions in Android M applications. The tool will assign a "Permissions Score" based on what permissions are being used vs. what permissions are being required. The tool will also distinguish between system permissions and 3rd party / advertisement permissions. Ads may check if permissions have already been granted, if they have, then use them. Otherwise they silently won’t, that is without a prompt to the user.

Dangerous system permissions are divided into nine groups:

| Permission Group   | Description                        | Permissions    | 
|--------------------|------------------------------------|----------------|  
| Calendar           | Managing calendars                 | READ_CALENDAR  |
|                    |                                    | WRITE_CALENDAR |
| Camera             | Taking photos and recording videos | CAMERA         |
| Contacts           | Managing contacts                  | READ_CONTACTS  |
|                    |                                    | WRITE_CONTACTS |
|                    |                                    | GET_ACCOUNTS   |
| Location           | Current device location            | ACCESS_FINE_LOCATION               |
|                    |                                    | ACCESS_COARSE_LOCATION               |
| Microphone         | Audio recording                    | RECORD_AUDIO               |
| Phone              | Dialing and managing phone calls   | READ_PHONE_STATE            |
|                    |                                    | CALL_PHONE               |
|                    |                                    | READ_CALL_LOG               |
|                    |                                    | WRITE_CALL_LOG               |
|                    |                                    | ADD_VOICEMAIL               |
|                    |                                    | USE_SIP               |
|                    |                                    | PROCESS_OUTGOING_CALLS               |
| Sensors            | Heart rate and similar data        | BODY_SENSORS            |
| SMS                | Sending and viewing messages       | SEND_SMS               |
|                    |                                    | RECEIVE_SMS               |
|                    |                                    | READ_SMS               |
|                    |                                    | RECEIVE_WAP_PUSH               |
|                    |                                    | RECEIVE_MMS               |
| Storage            | Accessing photos, media, and files | READ_EXTERNAL_STORAGE               |
|                    |                                    | WRITE_EXTERNAL_STORAGE               |

Users can grant all permissions within a group by requiring a single action -- which may result in overprivileging.


### Implementation
MPermission is written in Python 3. It consists of:
* Stand alone [Android Application Package (.apk file)][2] decompiler
* Source analysis driver
* Ignored permissions configuration file (including looking for dangerous permissions)
* SQLite database to persist analysis results

![](https://github.com/dan7800/MPermission/blob/master/docs/mpermission-subsystem-diagram.png)


The tool will have 4 stages of execution:  

1. Decompilation of .apk file 
2. Permission names and groups harvesting from AndroidManifest.xml
3. Searching source files for usage of each permission
4. Writing results of usage to SQLite database

The tool can synchronously execute over several .apks.

#### Analysis
To determine what permissions are used in the source the tool will search for commonly used functions to acquire permissions. Some of these include  
* `requestPermissions()` - requests permissions to be used 
* `checkSelfPermission()` - determines whether the user has been granted this permission
* `<uses-permission>` is when the application is seeking the user's permission to use some feature
* `<permission>` is when the application is requiring other apps to seek the user's permission to use a custom feature of the app These are the developer's own permissions.

### Project Goals

It's intended that the tool will be available to researchers and developers to highlight any over or underprivilege areas within their apps. The team is planning on analyzing 10 - 15 custom permissions-heavy apps as well as several apps that already exist in the Play Store.

Currently testing the following Android M apps:
* Facebook Messenger
* Instagram Layout
* Facebook Lite 2
* Facebook Lite 4
* New York Times
* Plex App
* Oracle Suite of Apps

License
----
BSD 
