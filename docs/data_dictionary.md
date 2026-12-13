# Data Dictionary

| Field | Type | Description | Example | If missing |
|---|---|---|---|---|
| timestamp | datetime (YYYY-MM-DD HH:MM:SS) | When the event happened | 2026-12-14 09:15:02 | Record rejected |
| source | text | System that produced the log | auth-server | Set to "unknown" |
| event_type | text | Kind of event: LOGIN_FAILED, LOGIN_SUCCESS, ACCESS_DENIED, FILE_ACCESS | LOGIN_FAILED | Record rejected |
| username | text | Account involved | ali | Set to "unknown" |
| source_ip | text | IP address of the request | 192.168.1.20 | Set to "unknown" |
| message | text | Original log message | Invalid password | Empty string |

## Log format
CSV with a header row:

timestamp,source,event_type,username,source_ip,message

## Example rows
2026-12-14 09:15:02,auth-server,LOGIN_FAILED,ali,192.168.1.20,Invalid password
2026-12-14 09:15:09,auth-server,LOGIN_FAILED,ali,192.168.1.20,Invalid password
2026-12-14 09:15:15,auth-server,LOGIN_SUCCESS,ali,192.168.1.20,User logged in

## Notes
- Timestamp format is YYYY-MM-DD HH:MM:SS in 24-hour time.
- Records with an invalid timestamp or a missing event_type are rejected and counted in the summary.
- All data is synthetic. No real users, passwords or IP addresses are used.