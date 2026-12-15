# SYS-301 — Lab 9 Report
## Digital Twin II — Modeling and Virtual Testing

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your own measurements, plots, and observations. Use the Lab 8 ESP32 state and light telemetry. Report light levels and errors in raw ADC counts.

## 1. Objective and setup

[Explain what the two-state model predicts and how you tested it virtually, in a clean hardware trial, and with the LED-to-LDR path blocked.]

**Physical setup** — [Describe LED–LDR placement, ambient lighting, and how you kept those conditions consistent between calibration and clean validation.]

## 2. Calibration and model parameters

Use settled readings only. Keep the calibration data separate from the clean validation data.

| GPIO state | Calibration sample count | Mean light (ADC counts) | Sample standard deviation (ADC counts) |
|---|---:|---:|---:|
| OFF | [ ] | [ ] | [ ] |
| ON | [ ] | [ ] | [ ] |

| Parameter | Value used |
|---|---:|
| Predicted OFF level | [ ] counts |
| Predicted ON level | [ ] counts |
| Absolute residual limit | [ ] counts |
| Settling time after reported GPIO changes | [ ] ms |
| Consecutive over-limit readings required for mismatch | [ ] |

[Show how you chose the residual limit from the calibration statistics. If you changed any of the suggested settings, state the reason.]

## 3. Virtual rehearsal

| Sequence step | Planned LED state | Relative time range (s) | Predicted plateau (ADC counts) |
|---|---|---|---:|
| 1 | OFF | [ ] | [ ] |
| 2 | ON | [ ] | [ ] |
| 3 | OFF | [ ] | [ ] |

[Insert the virtual prediction plot with elapsed test time on the horizontal axis and light level on the vertical axis.]

*Figure 1. [Identify the three predicted plateaus and when the planned state changes.]*

## 4. Clean hardware validation

Repeat the switching sequence on the physical module. Use scored samples from the separate clean trial. Each live prediction should use the reported GPIO state at that sample.

| LDR sample receipt time (UTC) | Reported GPIO | Predicted (counts) | Measured (counts) | Signed residual (counts) | Absolute error (counts) |
|---|---|---:|---:|---:|---:|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

[Add rows or attach the full scored-sample table. Signed residual = measured − predicted.]

**Clean-trial MAE** = [sum of absolute errors] ÷ [number of scored samples] = **[ ] ADC counts**

[Insert the live plot showing predicted and measured light on the same time axis.]

*Figure 2. [Identify the clean trial and describe where the measured and modeled levels differ.]*

## 5. Blocked-light and telemetry tests

Keep the reported GPIO state ON. Insert the card between the LED and LDR and record the three consecutive evaluated readings leading to the first alert. If an alert did not occur, record three consecutive scored readings and describe what the comparator displayed.

| Scored light sample time (UTC) | Reported GPIO | Predicted (counts) | Measured (counts) | Signed residual (counts) | Consecutive above limit | Alert status |
|---|---|---:|---:|---:|---:|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

| Follow-up test | Observed evidence |
|---|---|
| Card removed | [Record the next in-limit sample, if observed, and the resulting comparison status.] |
| Telemetry paused | [Record the Lab 8 freshness label and the Lab 9 comparison status while updates were missing.] |

[Insert timestamped Debug evidence of the mismatch with GPIO still reported ON. If your test produced no alert, attach the trace and explain why it did not trigger under your settings.]

## 6. Review questions

1. **What supplies the LED state during the virtual rehearsal and during live comparison?**  
   [Your answer.]
2. **Why should the clean validation samples be separate from the calibration readings?**  
   [Your answer.]
3. **Why does the comparator count new light readings instead of timer ticks?**  
   [Your answer.]
4. **What does a persistent mismatch establish, and what else could cause a similar residual?**  
   [Use the blocked-light test and name one other plausible cause.]

## 7. Conclusion

[Summarize the clean-trial error and whether the model detected the blocked path and recovered afterward. State one limitation of the calibrated model.]

## Submission checklist

- [ ] Demonstrated the virtual rehearsal, clean hardware trial, and blocked-light test.
- [ ] Included calibration data, model settings, both plots, and clean-trial MAE.
- [ ] Included timestamped mismatch evidence, recovery and stale-data observations, and review answers.
- [ ] Attached `SYS301_Lab09_<student-id>.json` and removed credentials from submitted files.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
