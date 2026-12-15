# SYS-301 — Lab 10 Report
## CPS Prediction — One-Second Light Forecast

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with observations from your own recording. Use ESP32 uptime for prediction and matching, and report light levels and errors in raw ADC counts.

## 1. Objective and setup

[Explain what you forecast one second ahead and how you compared the linear trend with the persistence baseline.]

| Setting | Value used |
|---|---|
| Team light telemetry topic | [ ] |
| Fixed LED state | [ON or OFF] |
| How ambient light was varied | [Describe how you produced steady light, a gradual change, and an abrupt change or reversal.] |
| Trend history window | [Number of readings.] |
| Forecast horizon and matching tolerance | [Both values, in milliseconds.] |
| Practice and evaluation recordings | [Identify each run. State when you reset the score before the later evaluation.] |

## 2. One matched forecast and observation

Copy one scored row from the **later evaluation recording**. Use the same actual value to calculate both forecast errors.

| Timing field | Value (ESP32 uptime, ms) |
|---|---:|
| Forecast issued | [ ] |
| Forecast target | [ ] |
| Matched observation | [ ] |
| Alignment error = observation time − target time | [ ] |

[Show that the target is 1000 ms after issuance, and verify whether the alignment error lies within ±250 ms.]

| Method | Forecast (ADC counts) | Matched actual value (ADC counts) | Absolute error (ADC counts) |
|---|---:|---:|---:|
| Recent linear trend | [ ] | [ ] | [ ] |
| Persistence baseline | [ ] | [same actual value] | [ ] |

[Show your absolute-error calculation for each forecast, using the absolute value of actual minus forecast.]

## 3. Time-aligned results

[Insert the evaluation dashboard chart with the measured series and both previously issued forecasts. Keep the legend and axes visible.]

*Figure 1. [Identify the evaluation recording and mark one ramp or reversal.]*

| Evaluation count | Value |
|---|---:|
| Scored matches used by both methods | [ ] |
| Forecasts discarded because the reading fell outside the matching interval | [ ] |

| Metric | Trend | Persistence |
|---|---:|---:|
| Sum of absolute errors (ADC counts) | [ ] | [ ] |
| Mean absolute error (ADC counts) | [ ] | [ ] |

**MAE** = sum of absolute errors ÷ number of scored matches. Use the same sample count for both methods. Report discarded forecasts separately.

[State which method had the lower MAE in this recording, or whether they tied. Support the comparison with the numerical results.]

## 4. Poor-trend case

Identify a matched observation where the trend’s absolute error exceeded persistence’s. If there was no such case in your evaluation recording, record that result and use a separate reversal trial for this section. Keep the evaluation MAEs in Section 3 unchanged.

| Evidence | Observation |
|---|---|
| Recording and matched observation time | [ ] |
| Recent light trend before issuance | [Rising, falling, or steady, with evidence from the chart.] |
| Actual light change by the target time | [ ] |
| Trend and persistence absolute errors | [ ] |

[Explain how the later change in light affected the trend extrapolation.]

## 5. Review questions

1. **How does the forecast window differ from the one-second prediction horizon?**  
   [Your answer.]
2. **Why compare forecast and observation times using ESP32 uptime?**  
   [Your answer.]
3. **Why are rejected observations excluded from both MAEs?**  
   [Your answer.]
4. **What changed in the light signal relative to the recent slope in your poor-trend case?**  
   [Refer to the evidence in Section 4.]

## 6. Conclusion and submission

[Summarize the later-recording comparison and state when the trend method helped or failed in your tests.]

- [ ] Demonstrated a scored row with issue, target, and observation times.
- [ ] Included the aligned chart, the worked comparison row, both MAEs, and the discarded-forecast count.
- [ ] Documented the poor-trend case and answered the review questions.
- [ ] Attached the Node-RED export `SYS301_Lab10_<student-id>.json` with credentials removed.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
