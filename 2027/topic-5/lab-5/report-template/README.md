# SYS-301 — Lab 5 Report
## MQTT Control of a Physical LED

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your own results. Record the command sent, the state reported by the ESP32, and what you observed at the physical LED as separate pieces of evidence.

## 1. Objective

[In one or two sentences, explain how you controlled the LED manually and how a detected phone motion triggered the automatic ON and timed OFF sequence.]

## 2. Hardware and MQTT configuration

| Hardware item | Setting used |
|---|---|
| ESP32 board | [Board model.] |
| LED output pin | [GPIO number used in both wiring and code.] |
| LED wiring | [Series resistor value, anode connection, and cathode connection.] |

[Insert a labeled circuit photo or diagram showing the ESP32 output pin, resistor, LED polarity, and ground.]

*Figure 1. [Describe the physical LED circuit.]*

| Message | Topic used | Publisher | Subscriber | Payload and QoS |
|---|---|---|---|---|
| LED command | [Team command topic.] | [ ] | [ ] | [ ] |
| Reported LED state | [Team state topic.] | [ ] | [ ] | [ ] |

## 3. Node-RED flow

[Insert a screenshot of your flow. Show the manual ON/OFF controls, MQTT Out, MQTT In, motion decision, and quiet-period Trigger. Include the Lab 4 connection if you used separate tabs.]

*Figure 2. [Explain how the manual and motion-based paths reach the shared command topic.]*

| Setting | Value used |
|---|---|
| Motion input field | [Name of the acceleration field used by the motion rule.] |
| Motion decision | [Stationary reference and deviation threshold, in m/s².] |
| Quiet-period Trigger | [Wait duration and whether new events extend it.] |

## 4. Verification results

| Test | Expected command or behavior | Observed command | Observed MQTT state | Observed physical LED | Pass or fail |
|---|---|---|---|---|---|
| Manual ON | `ON` | [ ] | [ ] | [ ] | [ ] |
| Manual OFF | `OFF` | [ ] | [ ] | [ ] | [ ] |
| Simulated motion input | `ON`, then `OFF` after about 3 s | [ ] | [ ] | [ ] | [ ] |
| Live phone motion | `ON` after a detected event | [ ] | [ ] | [ ] | [ ] |
| Live quiet period | `OFF` about 3 s after the last detected event | [ ] | [ ] | [ ] | [ ] |

[Insert a timestamped Debug trace showing a motion-triggered ON, the timed OFF, and the corresponding ESP32 state reports. Label command and state messages where they appear together.]

*Figure 3. [Identify the last motion-triggered ON and the timeout-generated OFF.]*

### Quiet-period measurement

Use two timestamps from the **Motion commands** Debug output for the same test run.

| Event or calculation | Value |
|---|---|
| Last motion-triggered `ON` before the quiet period | [Timestamp] |
| Timeout-generated `OFF` | [Timestamp] |
| Measured quiet interval = OFF time − last ON time | [ ] s |
| Configured Trigger interval | [ ] s |

[Compare the measured interval with the configured value. If another motion event arrived during the wait, explain how it affected the OFF time.]

## 5. Review questions

1. **Which topic carries commands, and which carries the firmware-reported state?**  
   [Your answer.]
2. **Why did you observe the physical LED after receiving the MQTT state?**  
   [Your answer.]
3. **If two motion events are detected one second apart, when should the flow send OFF?**  
   [Your answer.]
4. **Why might slow rotation of the phone fail to activate the motion rule?**  
   [Your answer.]

## 6. Conclusion

[Summarize whether manual control and motion-triggered control met the expected behavior. Describe any difference between the command, the reported GPIO state, and the observed LED, together with any correction you tested.]

## Submission checklist

- [ ] Demonstrated manual ON/OFF, motion-triggered ON, and quiet-period OFF.
- [ ] Included the wiring and Node-RED screenshots, completed test table, timing calculation, and Debug evidence.
- [ ] Attached the ESP32 sketch and Node-RED export named `SYS301_Lab05_<student-id>.json`.
- [ ] Included relevant Lab 4 nodes and Link connections if the integrated flow spans two tabs.
- [ ] Replaced Wi-Fi and MQTT passwords with placeholders in submitted files.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
