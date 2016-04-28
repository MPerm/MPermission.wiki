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
