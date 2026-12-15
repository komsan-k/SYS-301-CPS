# SYS-301 — Lab 4 Report
## Live Smartphone Sensing with phyphox

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section | [Lab section] |
| Date | [Date completed] |

Replace the bracketed prompts with your own observations. Use actual measurements and experiment timestamps from the Node-RED Debug output.

## 1. Objective

[In one or two sentences, explain what data you retrieved from the phone, what Node-RED calculated, and which conditions you compared.]

## 2. Flow and configuration

[Insert a screenshot of the wired Node-RED flow showing Inject, HTTP Request, Function, and Debug.]

*Figure 1. [Describe the path from the HTTP request to the measurement displayed in Debug.]*

| Component | Configuration used |
|---|---|
| phyphox experiment | [Name of the experiment and how Remote Access was enabled.] |
| Inject | [Configured polling interval in seconds.] |
| HTTP Request | [Method, endpoint path and query, and response format.] |
| Function | [Fields extracted, how invalid or paused measurements are handled, and how magnitude is calculated.] |
| Debug | [Message property displayed.] |

## 3. Acceleration measurements

Record one representative Debug entry per condition. For the stationary tests, take readings after the phone settles.

| Phone condition | Experiment time `t_s` (s) | x (m/s²) | y (m/s²) | z (m/s²) | Magnitude (m/s²) | Observation |
|---|---:|---:|---:|---:|---:|---|
| Flat and stationary | [ ] | [ ] | [ ] | [ ] | [ ] | [Axis with the largest absolute reading.] |
| On its side and stationary | [ ] | [ ] | [ ] | [ ] | [ ] | [Axis with the largest absolute reading.] |
| Moving | [ ] | [ ] | [ ] | [ ] | [ ] | [Describe the motion and the change observed.] |

[Insert labeled Debug screenshots for the three conditions. Make the experiment time, axis values, and magnitude readable.]

*Figure 2. [Identify the three conditions and the entries you used in the measurement table.]*

## 4. Snapshot timing and pause/resume test

### Snapshot timing

Choose two consecutive valid Debug entries from the **same experiment run**. Use `t_s` from the message payload for both readings.

| Quantity | Value |
|---|---:|
| First snapshot time | [ ] s |
| Next snapshot time | [ ] s |
| Snapshot gap (next time minus first time) | [ ] s |
| Configured polling interval | [ ] s |

[Compare the measured gap with the configured interval. If both `t_s` values match, explain what the two polls retrieved. Explain why the snapshot gap does not give you the phone's accelerometer sample rate.]

### Pause and resume

| Stage | Expected behavior | Observed behavior |
|---|---|---|
| Experiment running | New measurement entries appear. | [ ] |
| Experiment paused while polling continues | No new measurement entries appear. Earlier entries remain visible. | [ ] |
| Experiment resumed | New measurement entries appear again. | [ ] |

[Optional: Include timestamped Debug evidence or note the last valid entry before pause and the first valid entry after resume.]

## 5. Discussion and conclusion

1. **What changed when you moved the stationary phone from flat to its side?**  
   [Compare the dominant axes and magnitudes. Use your readings to explain the result.]
2. **What did you observe while the phone was moving?**  
   [Compare your moving sample with your stationary measurements.]
3. **Why could a brief motion appear in phyphox and be missed by Node-RED?**  
   [Relate the event duration to the polling interval and the endpoint's latest-value response.]

[Conclude whether the flow retrieved valid measurements in all three conditions and whether it resumed producing output after the experiment restarted.]

## Submission checklist

- [ ] Demonstrated live readings, the stationary orientation comparison, and the pause/resume test.
- [ ] Included the flow screenshot and labeled Debug evidence for all three conditions.
- [ ] Completed the measurement table, snapshot-gap calculation, and discussion.
- [ ] Attached the current-flow export named `SYS301_Lab04_<student-id>.json`.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
