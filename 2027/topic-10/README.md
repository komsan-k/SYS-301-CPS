# SYS-301 | Teaching Guide
## Lab 10 — CPS Prediction: One-Second Light Forecast

**Audience:** Students who have completed time-series logging and digital-twin modeling in Labs 6, 8, and 9.  
**Duration:** 120 minutes.  
**Resources:** Lab 8 ESP32 LED–LDR module and firmware, Mosquitto, Node-RED with FlowFuse Dashboard 2.0, and a controllable ambient light source. Reuse the existing `light/telemetry` stream. The companion manuscript contains the complete Node-RED Function code.

## Learning objectives

By the end of the session, students can:

1. Use past measurements to issue a one-second forecast without using future data.
2. Compare a rolling linear-trend forecast with a persistence baseline.
3. Match issued forecasts to later observations by ESP32 timestamp and score both methods on the same observations.
4. Interpret mean absolute error and explain why a recent trend can perform poorly when the signal changes direction.

## Preparation

- Upload the Lab 8 firmware and check that its light topic contains numeric `adc` and `uptime_ms` fields at approximately one report per second. Hold the LED in a fixed state throughout collection. OFF is convenient because the room light can then be varied independently of LED actuation.
- Check that moving a lamp or a card gradually creates a visible ADC ramp. Also prepare one abrupt light change or a reversal for the test recording. Avoid prolonged ADC saturation so both methods have a meaningful tracking problem.
- Keep the controller and virtual testing flows from earlier labs separate from the forecast branch. Use the existing manual control only to set the LED at the start of a recording.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–15 min | Recall the Lab 9 model and introduce a forecast indexed by one second into the future. | Identify what information is available at the issue time. |
| 15–35 min | Derive the trend and persistence methods and walk through a worked example. | Calculate both forecasts and their errors. |
| 35–60 min | Build the MQTT input, forecast Function, dashboard chart, and reset control. | Verify the first scored pair and identify its issue, target, and observation times. |
| 60–85 min | Guide a practice recording with stable light, a gradual ramp, and a reversal. | Check chart behavior, warm-up, rejected matches, and the output fields. |
| 85–110 min | Run a separate evaluation recording after resetting the flow. | Compare MAEs on matched rows and identify a poor trend forecast. |
| 110–120 min | Review checkpoint evidence and administer the quiz. | Explain one missed match and one error comparison. |

## Teaching notes

### Ask what each model uses

For each reading $y_k$ at time $t_k$, fit a straight-line slope $b_k$ over the four most recent valid measurements using ESP32 timestamps in seconds. The trend forecast starts at $y_k$ and adds one second of this slope. The persistence forecast carries $y_k$ forward unchanged. Both forecasts are made from information available at $t_k$. The trend forecast is bounded by the nominal ADC output range. [Forecasting: Principles and Practice — Simple methods and accuracy](https://otexts.com/fpp3/toolbox.html)

| Item | Worked example |
|---|---|
| Four past times and ADC values | 0 s → 1000, 1 s → 1020, 2 s → 1040, 3 s → 1060 |
| Fitted slope | +20 ADC counts/s |
| Forecast issue and target times | Issue at 3 s; target at 4 s |
| Trend and persistence forecasts | 1080 and 1060 ADC counts |
| If the later reading is 1075 | Absolute errors are 5 for trend and 15 for persistence |
| If the later reading is 900 instead | Absolute errors are 180 for trend and 160 for persistence |

### Match both forecasts to the same later reading

Record the forecast at issue time and wait for the next distinct sample. Use the sample for scoring only if its timestamp falls within **250 ms** of the one-second target. At the lab’s nominal cadence this accepts a next-sample gap of 750–1250 ms. If a gap is outside that window, discard the pending forecast and rebuild the four-reading history. Keep the previous scored totals within that run. Duplicate timestamps are ignored. The flow starts a new comparison if the device clock moves backwards, such as after a reset.

Both models receive exactly the same observations for scoring. A test MAE is the sum of absolute errors divided by the number of scored matches. Do not calculate the two MAEs from different rows. Use the practice recording to learn the tool and then reset before the separate evaluation. Keep the window length and matching tolerance fixed for the evaluation. [Forecasting: Principles and Practice — Evaluating forecast accuracy](https://otexts.com/fpp3/toolbox.html)

### Interpret the chart and common failure cases

The plot places the measured value and both **previously issued** forecasts at the time of their matched observation. Use the evaluation output to see the exact target time and alignment error. The horizontal axis is ESP32 elapsed time within the recording. The ESP32 uptime identifies the time between measurements; Node-RED Debug receipt times also reflect transport and processing delays.

A steady or gradually changing signal is a favorable test for trend extrapolation. An abrupt change can be missed by both methods, and a reversal can make the recent slope point in the wrong direction. Ask students to support the explanation with one actual row and the preceding chart segment. Whether the trend or persistence MAE is lower depends on the particular test recording.

## Checkpoint and marking

The checkpoint and report together are worth **3%**. The separate quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Show live measurements, a scored one-second pair, and two forecasts aligned with their later observation. | 1.5% |
| Report and flow export | Submit the aligned chart, later-recording comparison, matched sample count, MAEs, and one explained poor-trend case. | 1.5% |
| Individual quiz | Four questions at 0.5% each. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. If the current light reading is 1060 counts, what is the persistence forecast one second ahead? | 1060 counts. |
| 2. A forecast is issued at 4.00 s. Is a reading at 5.32 s within the scoring tolerance? | No. It is 320 ms later than the 5.00 s target, outside the ±250 ms tolerance. |
| 3. Why must both methods be evaluated on the same matched observations? | Comparing the same cases keeps missing readings and differing trial conditions from favoring one method. |
| 4. Give one condition where a linear trend can do worse than persistence. | A sudden reversal, because extrapolation carries the recent slope in the direction the signal has stopped moving. |

## References

- [Forecasting: Principles and Practice — The forecaster’s toolbox](https://otexts.com/fpp3/toolbox.html)
- [Node-RED — Writing Functions and storing context](https://nodered.org/docs/user-guide/writing-functions)
- [FlowFuse Dashboard — Chart widget](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)
