# SYS-301 | Teaching Guide
## Lab 9 — Digital Twin II: Modeling and Virtual Testing

**Audience:** Students who have completed Lab 8 live state synchronization.  
**Duration:** 120 minutes.  
**Resources:** Working Lab 8 firmware and Node-RED flow, the ESP32 LED–LDR module, Mosquitto, FlowFuse Dashboard 2.0, spreadsheet or calculator, and an opaque card. Reuse the Lab 8 firmware and three MQTT topics.

## Learning objectives

By the end of the session, students can:

1. Calibrate a two-state light-response model from separate OFF and ON measurements.
2. Rehearse a switching sequence in the model without sending commands to the ESP32.
3. Compare predicted and measured light on a separate hardware trial and quantify the normal error.
4. Distinguish a persistent model mismatch from a short transient or stale telemetry.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–15 min | Recall the Lab 8 distinction between requested, reported, and measured values. Introduce the two-state model. | Predict which inputs are available in virtual and live operation. |
| 15–35 min | Demonstrate calibration with steady ambient light and fixed sensor placement. | Collect two sets of settled ADC readings and set a residual limit. |
| 35–55 min | Demonstrate the virtual OFF → ON → OFF rehearsal on a relative time axis. | Predict the expected plateaus with the MQTT control path idle. |
| 55–85 min | Build the live comparison from the Lab 8 structured twin output. | Run a separate clean trial and compute mean absolute error. |
| 85–108 min | Introduce a blocked light path while the GPIO still reports ON. | Observe the residual and count the consecutive mismatches. Remove the card and check recovery. |
| 108–120 min | Review the evidence and administer the quiz. | Explain what a mismatch and a stale condition each establish. |

## Teaching notes

### Calibrate a model the students can test in one session

Use two calibrated steady-state means in ADC counts, $\mu_{\mathrm{OFF}}$ and $\mu_{\mathrm{ON}}$. For a chosen LED state $s$, the prediction is $\hat y=\mu_s$. In the virtual run the sequence supplies $s$. In the hardware comparison the latest fresh **reported GPIO state** supplies $s$. This allows the class to evaluate the optical response conditional on the output the controller reports. The requested state remains informative on the Lab 8 dashboard when command delivery is in question.

The model describes average settled light under the calibration conditions. Keep ambient lighting, optical alignment, and the divider fixed. Wait two seconds after the reported state changes before evaluating residuals, then adjust the wait if the actual module needs longer. This exercise avoids estimating fast transients from the roughly one-second telemetry stream.

### Set a residual limit and test it on fresh recordings

Calculate the mean and sample standard deviation for each calibration plateau. Use a starting residual limit $E=\max(10,3\max(s_{\mathrm{OFF}},s_{\mathrm{ON}}))$ ADC counts. This is a classroom rule of thumb, not a statistical guarantee. Use a separate clean recording and report its mean absolute error (MAE) using one prediction and measurement per scored sample. If the clean trial produces frequent alerts, investigate ambient drift, sensor noise, LED–LDR geometry, and settling time before repeating validation with any revised settings.

| Illustrative calibration or test | Value |
|---|---:|
| Mean light, LED OFF | 980 ADC counts |
| Mean light, LED ON | 1450 ADC counts |
| Largest calibration sample standard deviation | 12 ADC counts |
| Starting limit $E$ | 36 ADC counts |
| Two settled clean ON readings | 1438 and 1462 ADC counts |
| MAE over those two readings | 12 ADC counts |

The signed residual is $e=y-\hat y$. With the LED ON and a prediction of 1450, blocked-path readings of 1002, 1006, and 995 yield residuals of −448, −444, and −455. They trigger an alert on the third scored sample. Use a card between the LED and LDR while leaving the LDR exposed to the room. The firmware can still report ON. A residual alert establishes that the observation disagrees with the calibrated model. Other possible causes include changed ambient light or an LDR that has moved.

### Differentiate a mismatch, a transient, and missing data

| Situation | Live comparison behavior |
|---|---|
| Reported state has just changed | Wait for the settling interval and reset the mismatch count. |
| Both telemetry streams are fresh and the reading has settled | Score each new LDR measurement once. |
| Absolute residual exceeds the limit | Increase the consecutive mismatch count; flag at three. |
| A scored residual is within the limit | Reset the count and clear the mismatch indication. |
| Either required stream is stale | Suspend comparisons and reset the mismatch count. Show telemetry unavailable. |

Remind students that a periodic tick only recalculates age. It cannot count as an additional measurement. Ask them to compare the **virtual trace before the trial**, which shows planned plateaus, with the **live expected and measured traces**, which share the actual LDR receipt times.

## Checkpoint and marking

The practical checkpoint and report together are worth **3%**. The separate quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Rehearse the virtual sequence; show a clean hardware run, a persistent mismatch with GPIO still ON, and recovery after removing the card. | 1.5% |
| Report and flow export | Calibration table, model parameters, virtual and live plots, clean-trial MAE, timestamped mismatch trace, and Node-RED flow. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Which input selects the expected light plateau in virtual rehearsals and in the live comparison? | The planned state in the virtual rehearsal and the ESP32’s fresh reported GPIO state in the live comparison. |
| 2. The expected ON value is 1450 and the LDR measures 1002. What is the residual? | −448 ADC counts, using measured minus predicted. |
| 3. Why does the comparison ignore readings briefly after switching? | The model describes settled light. The pause also allows telemetry that arrived around the state change to settle before scoring. |
| 4. The LED reports ON and the light telemetry is stale. Should the flow increment its mismatch counter? | No. It has no new usable light observation. |

## References

- [Node-RED — Function nodes, context, and multiple outputs](https://nodered.org/docs/user-guide/writing-functions)
- [FlowFuse Dashboard — Line charts and data mappings](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)
