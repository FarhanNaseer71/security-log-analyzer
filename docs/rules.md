# Detection Rules (draft)

| Rule | Name | Condition | Threshold and window | Severity |
|---|---|---|---|---|
| R1 | Repeated failed logins | Several LOGIN_FAILED events for the same username or source IP | 5 failures within 2 minutes | Medium |
| R2 | Success after failures | A LOGIN_SUCCESS shortly after repeated failures for the same account | 3 or more failures followed by a success within 5 minutes | High |
| R4 | Unusual event volume | One username or IP produces far more events than normal | More than 50 events within 1 minute | Medium |
| R5 | Repeated access denied | Many ACCESS_DENIED events for the same username | 5 denials within 5 minutes | Medium |

## Severity criteria
- High: a pattern that may mean an account was compromised (R2).
- Medium: suspicious activity that needs review (R1, R4, R5).

## Alert fields
alert_id, timestamp, rule_name, severity, affected_entity, evidence

## Notes
- Thresholds and time windows will be stored in config/rules.json, not written into the code.
- An alert is an indicator that needs investigation. It is not proof of an attack.