# SYS-301 — Lab 12 Report
## Integrated CPS Demonstration and Verification

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your own results. Use the same evidence labels in the verification matrix and in the attached traces. If a test was not run, mark it **Not tested** and explain the reason.

## 1. Objective and system setup

[Explain what the integrated system does in AUTO and MOTION and what you tested during a blocked-light condition and Wi-Fi outage.]

| Configuration | Details used in the demonstration |
|---|---|
| Hardware and optical setup | [ESP32 board, LED pin, LDR ADC pin, and placement.] |
| AUTO thresholds | [Lower and upper ADC counts.] |
| TinyML model | [Lab 11 model header, training sessions, and model version or date.] |
| Optical model settings | [OFF and ON means, residual limit, settling time, and consecutive sample limit.] |
| MQTT team and dashboard | [Team topic prefix and dashboard path. Omit passwords.] |

[Insert a labeled diagram or screenshot of the setup. Show the phone, Node-RED, ESP32, LED–LDR path, and where the LED decision is made.]

*Figure 1. [Describe the system used for verification.]*

## 2. Verification matrix

Record the **actual reported mode**, measured or observed behavior, and a reference to your screenshot or trace where applicable.

| Test | Expected behavior | Actual result and evidence reference | Verdict |
|---|---|---|---|
| AUTO under dim and bright light | The LED switches ON below the lower threshold and OFF above the upper threshold. | [ ] | [ ] |
| AUTO control authority | A motion classification does not override the LDR decision in AUTO. | [ ] | [ ] |
| MOTION control | A reported shake turns ON, stationary holds, and a reported slow tilt turns OFF. | [ ] | [ ] |
| Missing motion | In MOTION, the LED turns OFF after about five seconds without a valid applied window. | [ ] | [ ] |
| Return to AUTO | The ESP32 reports AUTO and the LDR hysteresis rule governs the output. | [ ] | [ ] |
| Blocked light path | The ESP32 reports LED ON while the optical comparator flags a persistent mismatch. | [ ] | [ ] |
| Optical recovery | The first settled in-limit sample after removing the card clears the mismatch. | [ ] | [ ] |
| One-second forecast | Trend and persistence are scored against the same later measurement with LED output fixed. | [ ] | [ ] |
| Wi-Fi interruption | Dashboard telemetry becomes stale while local AUTO still switches the LED. | [ ] | [ ] |
| Wi-Fi restoration | Fresh telemetry returns with AUTO reported and ESP32 uptime continuing. | [ ] | [ ] |

## 3. Evidence from the integrated tests

### A. Mode change and matched TinyML result

| Observation | Recorded value |
|---|---|
| Mode request and first matching report | [Requested mode, reported mode, and timestamps.] |
| Phone feature vector and ESP32 result | [Shared `window_id`, feature values, reported class, and `inference_us`.] |
| Physical action | [Observed LED state and what the active mode should have done.] |

[Include a dashboard screenshot or Debug excerpt. If a gesture was misclassified, report the actual class and check whether the LED followed the rule for that class.]

### B. Optical mismatch and recovery

| Condition | Reported LED | Expected light (counts) | Measured light (counts) | Residual (measured − expected) | Mismatch status / time |
|---|---|---:|---:|---:|---|
| Before card insertion | [ ] | [ ] | [ ] | [ ] | [ ] |
| During blockage, first alert or last scored sample | [ ] | [ ] | [ ] | [ ] | [ ] |
| After removing the card | [ ] | [ ] | [ ] | [ ] | [ ] |

[Reference the residual trace. Record how many consecutive scored readings exceeded the configured limit before the alert.]

### C. One-second forecast at fixed LED output

**Fixed reported mode and LED state** — [ ]  
**Issue / target / matched observation uptime** — [ ] / [ ] / [ ] ms  
**Alignment error** — [Observation uptime − target uptime, in ms.]

| Method | Forecast (counts) | Matched actual reading (counts) | Absolute error (counts) |
|---|---:|---:|---:|
| Trend | [ ] | [ ] | [ ] |
| Persistence | [ ] | [Same observation.] | [ ] |

[Reference one scored Debug row or aligned chart. State why switching the LED would start a new forecast segment.]

### D. Wi-Fi outage and local control

**Interruption performed** — [Describe what was disconnected. If only the broker was interrupted, label this as an MQTT outage.]

| Phase | ESP32 uptime (ms) | Serial Wi-Fi field | ADC count and physical LED state | Dashboard freshness and mode |
|---|---:|---|---|---|
| Before interruption | [ ] | [ ] | [ ] | [ ] |
| During interruption, below lower threshold | [ ] | [ ] | [ ] | [ ] |
| During interruption, above upper threshold | [ ] | [ ] | [ ] | [ ] |
| After reconnection | [ ] | [ ] | [ ] | [ ] |

[Insert the USB Serial excerpt from the interruption and reference the dashboard’s stale and fresh indications. Note whether the recorded uptime shows a reboot.]

## 4. Review questions

1. **What owns the physical LED output in each mode?** [Use evidence from the mode authority test.]
2. **Why can the optical model flag a mismatch while the GPIO still reports ON?** [Refer to your measured light and residual.]
3. **Why does the forecast reset when the LED changes state?** [Explain what happens to the old trend window.]
4. **How did you verify that AUTO continued during Wi-Fi loss?** [Identify the local evidence and the dashboard evidence separately.]

## 5. Conclusion and submission

[Summarize which behaviors passed, which failed or could not be tested, and what you changed or would retest. Tie each statement to evidence in the matrix.]

- [ ] Included the completed verification matrix and a dashboard screenshot.
- [ ] Included a matched motion result, optical trace, forecast pair, and USB Serial outage excerpt.
- [ ] Attached the ESP32 sketch, generated `motion_model.h`, and Node-RED export `SYS301_Lab12_<student-id>.json`.
- [ ] Removed network credentials from submitted files.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
