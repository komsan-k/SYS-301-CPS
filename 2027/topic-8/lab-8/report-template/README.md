# SYS-301 — Lab 8 Report
## Digital Twin I — Live State Synchronization

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your observations. Use the timestamps from Node-RED Debug and report the LDR readings in raw ADC counts.

## 1. Objective

[Explain how your twin represents the lighting module and what you verified during the command and disconnect/reconnect tests.]

## 2. Setup and state model

[Insert a screenshot of the Node-RED flow showing the manual command branch, the two MQTT telemetry branches, the freshness tick, and the twin Function.]

*Figure 1. [Briefly describe how messages reach the twin.]*

| Twin entry | Source or team topic | Value and unit | Update rule |
|---|---|---|---|
| Requested LED state | [Node-RED command source and command topic.] | [ ] | [What event updates the recorded request?] |
| ESP32-reported GPIO state | [Team state topic.] | [ ] | [What message updates the state and its receipt time?] |
| Measured light | [Team light telemetry topic.] | [ ] | [What message updates the reading and its receipt time?] |

**Configured stale timeout** — [ ] s  
**Freshness check interval** — [ ] s

[Insert a dashboard screenshot showing the three entries and their timestamps.]

*Figure 2. [Identify the trial stage shown in this screenshot.]*

## 3. Command and physical response

Hold ambient light steady. Complete the table using one ON command and one OFF command. Use UTC timestamps for the request and reported state. Record LDR samples before and after the switch once the reading has settled.

| Trial | Requested state and request time (UTC) | Matching GPIO report and receipt time (UTC) | LDR before → after (ADC counts) | Receipt time of the after sample (UTC) | Observed physical LED |
|---|---|---|---|---|---|
| Manual ON | [ ] | [ ] | [ ] | [ ] | [ ] |
| Manual OFF | [ ] | [ ] | [ ] | [ ] | [ ] |

[Insert or quote a short Debug excerpt showing the `request`, `state`, and `light` events for one trial. Explain how you associated the report with the request.]

## 4. Telemetry loss and recovery

**Interruption method** — [ESP32 link interrupted, device power-cycled, or other method actually used.]  
**Broker reachability during the interruption** — [Reachable, unreachable, or unverified. Describe how you checked.]

| Phase | Last requested state | Reported GPIO value and freshness | Measured light and freshness | Timestamp or evidence |
|---|---|---|---|---|
| Before interruption | [ ] | [ ] | [ ] | [ ] |
| During interruption, after timeout | [ ] | [ ] | [ ] | [ ] |
| After first GPIO report on recovery | [ ] | [ ] | [ ] | [ ] |
| After first light sample on recovery | [ ] | [ ] | [ ] | [ ] |

If both streams recovered before your next observation, record their individual update times from Debug. If the device restarted, compare its first new reported state with the last request and note any reset of device uptime.

| Freshness check | Last valid receipt before interruption (UTC) | First stale indication (UTC) | Observed interval (s) |
|---|---|---|---:|
| GPIO telemetry | [ ] | [ ] | [ ] |
| Light telemetry | [ ] | [ ] | [ ] |

[Compare the observed intervals with the configured timeout and the freshness check interval.]

## 5. Review questions

1. **Which message updates each of the three displayed values?**  
   [Your answer.]
2. **Why can requested ON appear while the GPIO field still shows OFF?**  
   [Your answer.]
3. **If light is stale but the GPIO report is fresh, what data are still arriving?**  
   [Your answer.]
4. **After an ESP32 restart, why can the last requested state differ from the first reported GPIO state?**  
   [Your answer.]

## 6. Conclusion

[Summarize the evidence for state synchronization, whether the measured light followed the physical LED action, and whether fresh telemetry restored each stale field.]

## Submission checklist

- [ ] Demonstrated command, GPIO report, measured light response, and telemetry loss/recovery.
- [ ] Included the dashboard screenshot, timestamped Debug trace, and completed test tables.
- [ ] Attached the ESP32 sketch and the Node-RED export `SYS301_Lab08_<student-id>.json`.
- [ ] Replaced saved network credentials with placeholders in submitted files.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
