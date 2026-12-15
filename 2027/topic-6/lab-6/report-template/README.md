# SYS-301 — Lab 6 Report
## Dashboard and Time-Series Logging

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your own observations. Use actual dashboard evidence and CSV rows from your Node-RED session.

## 1. Objective

[Explain what the dashboard monitors and how you used the CSV log to trace a motion-triggered LED event.]

## 2. Dashboard and logging setup

[Insert a dashboard screenshot showing the acceleration chart, reported LED state, phone-data freshness, and MQTT connection status.]

*Figure 1. [Identify the four displays and describe the system state at the time of capture.]*

| Setting | Value or source used |
|---|---|
| Acceleration chart input and unit | [Field plotted and unit.] |
| ESP32 reported LED state | [MQTT topic subscribed to.] |
| Phone-data freshness | [Timeout and signal that restarts it.] |
| MQTT connection status | [Node monitored by the Status node.] |
| CSV file | [Filename, write mode, and timestamp source.] |

## 3. Dashboard verification

| Check | Expected behavior | Observed behavior / evidence |
|---|---|---|
| Normal operation | New acceleration points appear, phone data shows `online`, and the reported LED state updates after a command. | [ ] |
| Phone paused | New chart points stop. Phone data shows `stale` after about three seconds without a valid reading. MQTT can remain connected. | [ ] |
| Phone resumed | Chart updates resume, and the next accepted reading restores `online`. | [ ] |

[State what the MQTT connection widget showed while phyphox was paused.]

## 4. CSV event trace

Paste a short excerpt from one isolated motion trial. Include the motion sample, the ON command and matching ON state report, and the later OFF command and state report. Keep the header and the original timestamps.

```csv
utc,event,value,unit,experiment_s
[Paste your CSV rows here.]
```

[Explain how you matched the ON report to the ON command in this trial. Report what you observed at the physical LED during the ON and OFF phases.]

## 5. Command-to-state timing

Use the **UTC timestamps** from the matching ON rows in your excerpt. Select a pair from an isolated trial with a clearly identifiable command and report.

| Timing item | Recorded value |
|---|---|
| ON command timestamp in UTC | [Timestamp from the `command` row.] |
| Matching ON state timestamp in UTC | [Timestamp from the `state` row.] |
| Command-to-state interval = state timestamp − command timestamp | [ ] ms |

[Show the subtraction and explain which parts of the message path contribute to the measured interval.]

## 6. Review questions

1. **Why use separate `command` and `state` labels if both can carry `ON`?**  
   [Your answer.]
2. **What can you infer from the MQTT connection and phone-data widgets when phone readings stop?**  
   [Explain what each widget indicates.]
3. **What does the measured command-to-state interval represent?**  
   [Name the two observed events that bound it.]
4. **Why store UTC and the phone’s experiment time in separate columns?**  
   [Explain how each time field is used.]

## 7. Conclusion

[State whether the dashboard and log met the expected behavior. Note any gaps in the evidence and describe what happened after you retested.]

## Submission checklist

- [ ] Demonstrated the dashboard and the phone pause/resume test.
- [ ] Included the dashboard screenshot, completed verification table, CSV excerpt, and timing calculation.
- [ ] Answered all review questions and attached `SYS301_Lab06_<student-id>.json`.
- [ ] Included the relevant acquisition and Link nodes if the flow spans tabs, and replaced saved credentials with placeholders.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
