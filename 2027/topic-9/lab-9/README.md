# SYS-301 | Lab 9
## Digital Twin II — Modeling and Virtual Testing

**Estimated time:** 120 minutes.  
**Requirements:** An operating Lab 8 ESP32 LED–LDR circuit and firmware, Mosquitto, Node-RED with FlowFuse Dashboard 2.0, a calculator or spreadsheet, and an opaque card.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Calibrate a light-response model for the LED’s settled OFF and ON states. Rehearse a switching sequence in Node-RED, validate the model with a separate hardware trial, and test whether the twin flags a persistent mismatch when the LED’s light path is blocked.

## A. Collect calibration data

1. Begin with the Lab 8 working flow. Save a backup and use one running copy of the LED controls. Add the Lab 9 nodes to the same tab as the **Update lighting twin** Function. Check that both Lab 8 telemetry fields are fresh.
2. Keep the LED and LDR fixed and hold ambient light steady. Send OFF, wait for the light readings to settle, and record at least **10 distinct** light measurements. Count one sample per new `light` event. Send ON and repeat. Use the GPIO report to identify the LED state for each plateau.
3. Calculate the mean and sample standard deviation of each set. Use ADC counts and round your means to a sensible precision. The starting residual limit is the larger of **10 ADC counts** and **three times the larger sample standard deviation**.

| Calibration condition | Number of samples | Mean (ADC counts) | Sample standard deviation (ADC counts) |
|---|---:|---:|---:|
| Settled LED OFF | [ ] | [ ] | [ ] |
| Settled LED ON | [ ] | [ ] | [ ] |

Use your own means for all later tests. If their separation is small relative to noise, adjust the optical setup and repeat calibration before testing a blockage.

## B. Load the shared model and rehearse virtually

The model predicts the calibrated OFF mean when OFF and the calibrated ON mean when ON. It models the **settled light level**. The virtual chart steps instantly between plateaus.

1. Add an Inject node named **Load light model** with JSON payload of the following form. Replace the example values with your calibration results. Connect it to a Change node that sets `flow.lightModel` to the value of `msg.payload`. Deploy and click **Load light model** before testing.

```json
{"off":980,"on":1450,"limit":36,"settleMs":2000,"minConsecutive":3}
```

2. Add another Inject named **Rehearse sequence** with JSON payload `{"states":["OFF","ON","OFF"],"dwell_s":8}`. Wire it to a Function named **Virtual light response** with **one output**. Paste the code below. Connect it only to a virtual chart; leave it unwired from MQTT Out.

```javascript
const model = flow.get("lightModel");
const plan = msg.payload;

if (!model || ![model.off, model.on].every(Number.isFinite)) {
    node.warn("Load the calibrated light model first");
    return null;
}

if (!plan || !Array.isArray(plan.states) || plan.states.length === 0 ||
    plan.states.length > 30 ||
    plan.states.some(state => state !== "ON" && state !== "OFF") ||
    !Number.isInteger(plan.dwell_s) || plan.dwell_s < 1 || plan.dwell_s > 60) {
    node.warn("Enter an ON/OFF sequence and a dwell of 1–60 seconds");
    return null;
}

const points = [{ payload: [] }];
for (const [index, state] of plan.states.entries()) {
    const predicted = state === "ON" ? model.on : model.off;
    for (let sec = 0; sec < plan.dwell_s; sec += 1) {
        points.push({
            topic: "Virtual prediction",
            t_s: index * plan.dwell_s + sec,
            payload: predicted
        });
    }
}
return [points];
```

3. Configure the virtual FlowFuse `ui-chart` as **Line**, **Linear** X-axis, **Append**, series from `msg.topic`, X from the message property **t_s**, and Y from **payload**. Use step interpolation if available. Label the axes **Elapsed test time (s)** and **Light (ADC counts)**. Click **Rehearse sequence** and capture the three expected plateaus. Sending `payload: []` first clears the virtual chart for the new rehearsal. [FlowFuse Dashboard — Chart widgets](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)

## C. Compare the model with the physical module

Use output 4 of Lab 8’s **Update lighting twin** Function. It carries `event` plus the timestamped `reported` and `light` entries. Fan this output to a new Function named **Compare expected and measured light** with **three outputs**. Paste the following code.

```javascript
const model = flow.get("lightModel");
const twin = msg.payload;
if (!model || ![model.off, model.on, model.limit, model.settleMs].every(Number.isFinite) ||
    model.limit < 0 || model.settleMs < 0 ||
    !Number.isInteger(model.minConsecutive) || model.minConsecutive < 1) {
    return [null, { payload: "Load valid model settings" }, null];
}
if (!twin) return null;

const modelKey = JSON.stringify(model);
let state = context.get("comparison");
if (!state || state.modelKey !== modelKey) {
    state = { modelKey, gpio: null, sinceMs: null, count: 0 };
}

const reported = twin.reported;
if (!reported || reported.status !== "fresh" ||
    (reported.value !== "ON" && reported.value !== "OFF")) {
    state.gpio = null;
    state.sinceMs = null;
    state.count = 0;
    return showStatus("Waiting for fresh GPIO state");
}

const changed = state.gpio !== reported.value;
if (changed) {
    state.gpio = reported.value;
    state.sinceMs = Date.parse(reported.atUtc);
    state.count = 0;
}

const light = twin.light;
if (!light || light.status !== "fresh") {
    state.count = 0;
    return showStatus("Waiting for fresh light telemetry");
}

if (twin.event !== "light") {
    return changed ? showStatus("Waiting for light to settle") : null;
}

const sampleMs = Date.parse(light.atUtc);
if (!Number.isFinite(sampleMs) || !Number.isFinite(state.sinceMs) ||
    !Number.isFinite(light.value)) return null;
if (sampleMs - state.sinceMs < model.settleMs) {
    state.count = 0;
    return showStatus("Waiting for light to settle");
}

const predicted = state.gpio === "ON" ? model.on : model.off;
const measured = light.value;
const residual = measured - predicted;
state.count = Math.abs(residual) > model.limit ? state.count + 1 : 0;
const mismatch = state.count >= model.minConsecutive;
context.set("comparison", state);

return [
    [
        { topic: "Predicted", payload: predicted, sample_ms: sampleMs },
        { topic: "Measured", payload: measured, sample_ms: sampleMs }
    ],
    { payload: (mismatch ? "Mismatch" : "Monitoring") +
        " | residual: " + residual.toFixed(1) +
        " ADC | consecutive above limit: " + state.count },
    {
        payload: {
            sampleUtc: light.atUtc,
            gpio: state.gpio,
            predicted,
            measured,
            residual,
            absoluteError: Math.abs(residual),
            consecutive: state.count,
            mismatch
        }
    }
];

function showStatus(text) {
    context.set("comparison", state);
    return [null, { payload: text }, null];
}
```

| Function output | Connect to | Settings |
|---|---|---|
| 1 | Live `ui-chart` | **Line**, **Timescale**, **Append**, series from `msg.topic`, X from message property **sample_ms**, Y from **payload**, legend enabled. |
| 2 | `ui-text` | Label **Comparison status**; show `msg.payload`. |
| 3 | Debug | Display the structured `msg.payload` with prediction, measurement, residual, and alert flag. |

The comparator uses the reported GPIO state to choose a plateau. It ignores the first two seconds after a reported state change, then scores **new** light messages while both telemetry entries are fresh. The signed residual is measured minus predicted. A mismatch appears on the third consecutive scored reading whose absolute residual exceeds the limit. One scored reading within the limit resets the count. The check compares optical response with the calibrated model; a mismatch can also result from a change in ambient light or position.

## D. Run a clean test and a blocked-light test

1. **Clean validation.** With the model loaded, repeat the virtual OFF → ON → OFF schedule manually on the physical module. Hold each state for about eight seconds, wait for the report, and leave the hardware arrangement unchanged. Collect scored samples from the Debug output. Use a separate recording from the calibration data. In a spreadsheet or calculator, take the mean of their `absoluteError` values. Report the **MAE in ADC counts** with the number of samples. Keep both virtual and live plots.
2. **Blocked light path.** Switch ON and wait for normal scoring. Hold a card between the LED and LDR without shading the LDR from the surrounding room. Keep the ESP32 reporting ON. Hold the card until at least three new samples have been evaluated. Record consecutive residuals and the first alert. Remove the card and record how the alert responds to the next in-limit reading.
3. **Freshness check.** Pause ESP32 telemetry long enough for Lab 8 to mark it stale. Verify that the comparator waits for fresh data. If you power-cycle the device, record it as a restart and wait for the state and light reports before starting a new trial.

| Trial | Evidence to collect | Observed result |
|---|---|---|
| Virtual rehearsal | Expected OFF, ON, OFF plateaus and relative times | [ ] |
| Clean hardware run | Predicted and measured light; sample count; clean MAE | [ ] |
| Blocked path while GPIO reports ON | Three consecutive signed residuals and the alert time | [ ] |
| Card removed | A scored sample within the limit and status after recovery | [ ] |
| Telemetry paused | Freshness label and comparator status | [ ] |

If a clean trial produces frequent alerts, inspect the measured variation, settling time, and ambient lighting. If the card test fails to exceed the limit, check that the LED significantly affects the LDR and that the card interrupts that path. Document any adjustment and run a new clean validation after changing model settings.

## Review questions

1. What supplies the LED state for the virtual rehearsal and for live comparison?
2. Why should the clean validation samples be separate from the calibration readings?
3. Why does the comparator use three consecutive light readings instead of three timer ticks?
4. What can a blocked-light alert tell you while the GPIO report is still ON? Name another cause that can generate a similar residual.

## Checkpoint and submission

Show the virtual sequence, the clean measured comparison, and the persistent mismatch with the LED still reported ON. Submit your calibration table, model settings, both plots, clean-trial MAE calculation, timestamped alert evidence, review answers, and the Node-RED export `SYS301_Lab09_<student-id>.json`. Remove credentials before submission.
