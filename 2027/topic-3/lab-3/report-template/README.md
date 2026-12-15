# SYS-301 — Lab 3 Report
## Missing Data and Timeouts in Node-RED

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section | [Lab section] |
| Date | [Date completed] |

Replace the bracketed prompts with your own work. Use the actual Debug messages and timestamps from your tests.

## 1. Objective

[In one or two sentences, explain what your flow monitors, when it reports a stale reading, and how you verified recovery.]

## 2. Flow and configuration

[Insert a screenshot of the wired Lab 3 flow. Include the simulated sensor, Pause and Resume controls, Switch gate, online and timeout branches, and Debug node.]

*Figure 1. [Describe how the flow monitors incoming readings.]*

| Component | Configuration used |
|---|---|
| Simulated sensor | [Numeric value, topic, and sending interval.] |
| Pause and Resume controls | [Boolean values and the flow variable they update.] |
| Switch gate | [Condition that allows a reading through.] |
| Online branch | [How the reading is preserved and the online status is set.] |
| Trigger timeout branch | [Initial output, wait time, delay extension setting, and delayed status.] |
| Debug | [Output mode used to inspect the complete message.] |

## 3. Verification results

[Describe how you interrupted and restored the stream while keeping the flow deployed.]

| Test | Expected result | Actual observation | Pass or fail |
|---|---|---|---|
| Normal operation | About one `online` message per second and no `stale` message during at least five readings. | [Record the number and approximate interval of readings observed.] | [ ] |
| Sustained pause | One `stale` message about 3 seconds after the last accepted reading. | [Record how many stale messages appeared during the pause.] | [ ] |
| Recovery | The next accepted reading produces `online` with the numeric light value 35. | [Record the first status and light value after Resume.] | [ ] |
| Repeat outage | A second sustained pause produces one new `stale` message. | [Record what happened during the second pause.] | [ ] |

## 4. Timeout measurement

| Event | Debug timestamp |
|---|---|
| Last `online` before the first outage | [hh:mm:ss, including fractional seconds if displayed] |
| First `stale` notification | [hh:mm:ss, including fractional seconds if displayed] |
| First `online` after Resume | [hh:mm:ss, including fractional seconds if displayed] |

**Measured timeout** = first stale timestamp − last online timestamp = **[ ] s**

[Compare the measured interval with the configured 3 seconds. Use the precision shown in Debug.]

[Insert one or more Debug screenshots showing normal updates, the first stale notification, and the first online message after recovery. Keep their timestamps visible.]

*Figure 2. [Identify the messages used in your timing calculation.]*

## 5. Review questions

1. Why can several consecutive readings of 35 still indicate a healthy stream?  
   [Your answer.]

2. What happens to the timer when another reading arrives two seconds after the previous one?  
   [Your answer.]

3. Why is the timeout measured from the last accepted reading instead of the Pause button press?  
   [Your answer.]

4. What does a stale notification tell you about data availability? What additional evidence would help you identify the cause of the outage?  
   [Your answer.]

## 6. Conclusion

[State whether the flow detected the interruption, recovered on the next accepted reading, and correctly handled the second outage. Describe any configuration change you made after testing.]

## Submission checklist

- [ ] Demonstrated normal operation, timeout, and recovery at the live checkpoint.
- [ ] Included the flow screenshot and timestamped Debug evidence.
- [ ] Completed the verification table, timeout calculation, and review questions.
- [ ] Attached the current-flow export named `SYS301_Lab03_<student-id>.json`.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
