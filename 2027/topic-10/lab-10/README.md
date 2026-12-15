# SYS-301 | Lab 10
## CPS Prediction — One-Second Light Forecast

**Estimated time:** 120 minutes.  
**Requirements:** Lab 8 ESP32 LED–LDR hardware and firmware, a local MQTT broker, Node-RED, FlowFuse Dashboard 2.0, and a lamp or card for varying ambient light.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Forecast the LDR reading **one second ahead** from its recent trend. Compare it with a persistence baseline that carries forward the most recent reading. Use the same later measurements to evaluate both methods.

## A. Prepare the sensor and the data path

1. Reuse the Lab 8 firmware and wiring. Subscribe from Node-RED to your team’s `sys301/team01/light/telemetry` topic (replace `team01` as needed). Use QoS 0 and configure MQTT In to output a **parsed JSON object**.
2. Verify that the ESP32 sends `adc` and `uptime_ms` about once per second. The ADC reading is in raw counts. The uptime is the ESP32’s time since boot in milliseconds.
3. Use the Lab 8 manual command, if needed, to set the physical LED **OFF**. Keep its state fixed during each recording. Vary ambient light by moving a lamp or a card. Pause any earlier flows that would switch the LED automatically.

```mermaid
flowchart LR
    A["LDR and ESP32"] -->|"ADC and uptime via MQTT"| B["Store recent readings"]
    B --> C["Issue both forecasts"]
    C --> D["Match the next reading"]
    D --> E["Plot and compare error"]
```

## B. Forecast methods and worked example

For each valid reading at time $t_k$, let $y_k$ be its ADC count. The trend method fits a slope $b_k$ to the last four measurements versus ESP32 time in seconds. It anchors the forecast at the latest reading.

| Method | One-second forecast |
|---|---|
| Persistence | $\hat y(t_k+1)=y_k$ |
| Recent linear trend | $\hat y(t_k+1)=y_k+b_k(1\,\mathrm{s})$, bounded to 0–4095 ADC counts |

For readings of 1000, 1020, 1040, and 1060 counts at 0, 1, 2, and 3 s, the slope is +20 counts/s. At 3 s, issue forecasts of **1080** (trend) and **1060** (persistence) for 4 s. If the observation at 4 s is 1075, the absolute errors are 5 and 15 counts. The observation at 4 s is used for scoring after it arrives. [Forecasting: Principles and Practice — The forecaster’s toolbox](https://otexts.com/fpp3/toolbox.html)

## C. Implement the predictor in Node-RED

Connect your MQTT In node to a Function named **Forecast and score light**. Set the Function to **two outputs** and paste the code below. Also add a manual **Reset recording** Inject node that sends a Boolean `msg.reset = true` directly to this Function.

```javascript
const HORIZON_MS = 1000;
const TOLERANCE_MS = 250;
const WINDOW_SIZE = 4;

function emptyRun() {
    return {
        originMs: null, samples: [], pending: null,
        scored: 0, discarded: 0, trendSum: 0, persistenceSum: 0
    };
}

if (msg.reset === true) {
    context.set("lightForecastRun", emptyRun());
    return [{ payload: [] }, { payload: { event: "reset" } }];
}

const data = msg.payload;
if (msg.retain === true || !data ||
    !Number.isInteger(data.adc) || data.adc < 0 || data.adc > 4095 ||
    !Number.isInteger(data.uptime_ms) || data.uptime_ms < 0) return null;

const current = { t: data.uptime_ms, y: data.adc };
let run = context.get("lightForecastRun") || emptyRun();
const last = run.samples[run.samples.length - 1];
if (last && current.t === last.t) return null;

let scores = null;
let chart = null;
let notice = null;

if (last && current.t < last.t) {
    run = emptyRun();
    chart = { payload: [] };
    notice = "device clock restarted or packet arrived out of order";
} else if (last && Math.abs(current.t - last.t - HORIZON_MS) > TOLERANCE_MS) {
    if (run.pending) run.discarded += 1;
    run.samples = [];
    run.pending = null;
    notice = "gap outside tolerance; rebuilding trend window";
}

if (run.originMs === null) run.originMs = current.t;

if (run.pending) {
    const issued = run.pending;
    const trendError = Math.abs(current.y - issued.trend);
    const persistenceError = Math.abs(current.y - issued.persistence);
    const elapsed = (current.t - run.originMs) / 1000;

    run.scored += 1;
    run.trendSum += trendError;
    run.persistenceSum += persistenceError;
    chart = [
        { topic: "Measured", elapsed_s: elapsed, payload: current.y },
        { topic: "Trend forecast", elapsed_s: elapsed, payload: issued.trend },
        { topic: "Persistence forecast", elapsed_s: elapsed, payload: issued.persistence }
    ];
    scores = {
        event: "scored",
        issueUptimeMs: issued.issueMs,
        targetUptimeMs: issued.issueMs + HORIZON_MS,
        observedUptimeMs: current.t,
        alignmentErrorMs: current.t - (issued.issueMs + HORIZON_MS),
        elapsed_s: elapsed,
        actual: current.y,
        trend: issued.trend,
        persistence: issued.persistence,
        trendAbsoluteError: trendError,
        persistenceAbsoluteError: persistenceError,
        scoredCount: run.scored,
        discardedForecasts: run.discarded,
        trendMAE: run.trendSum / run.scored,
        persistenceMAE: run.persistenceSum / run.scored
    };
}

run.samples.push(current);
if (run.samples.length > WINDOW_SIZE) run.samples.shift();

if (run.samples.length === WINDOW_SIZE) {
    const points = run.samples.map(sample => ({
        x: (sample.t - current.t) / 1000,
        y: sample.y
    }));
    const meanX = points.reduce((sum, p) => sum + p.x, 0) / points.length;
    const meanY = points.reduce((sum, p) => sum + p.y, 0) / points.length;
    let covariance = 0;
    let variance = 0;
    for (const p of points) {
        covariance += (p.x - meanX) * (p.y - meanY);
        variance += (p.x - meanX) ** 2;
    }
    const slope = covariance / variance;
    const estimate = current.y + slope * HORIZON_MS / 1000;
    run.pending = {
        issueMs: current.t,
        trend: Math.max(0, Math.min(4095, estimate)),
        persistence: current.y
    };
} else {
    run.pending = null;
}

context.set("lightForecastRun", run);

const diagnostic = scores || {
    event: notice ? "new segment" : "warm-up",
    reason: notice || "waiting for the first forecast match",
    samplesInWindow: run.samples.length,
    pendingTargetUptimeMs: run.pending ? run.pending.issueMs + HORIZON_MS : null,
    discardedForecasts: run.discarded
};
return [chart, { payload: diagnostic }];
```

### Display and check the outputs

| Function output | Connect to | Configuration |
|---|---|---|
| 1 | FlowFuse `ui-chart` | Line, **Linear** X-axis, Append, series from `msg.topic`, X from message property `elapsed_s`, Y from `msg.payload`, and legend enabled. Label axes **Elapsed recording time (s)** and **Light (ADC counts)**. |
| 2 | Debug | Display the complete `msg.payload` so you can inspect issue, target, and observation times and both running MAEs. |

Deploy and open the chart and Debug sidebar. The first four consecutive valid readings build the initial trend window. The following accepted reading scores the first pair. The chart places the two issued forecasts and the observed reading at the **matched observation time** so you can compare them directly. The Debug row retains the exact one-second target. [FlowFuse Dashboard — Chart data mappings](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)

A next reading may score a forecast if its uptime is 750–1250 ms after the issue reading. This is equivalent to being within ±250 ms of the one-second target. A gap or irregular increase outside that window discards any pending forecast and starts a new four-reading window, while existing scored totals remain in the current run. Duplicate timestamps are ignored. If the device clock moves backwards, the flow clears the previous run. [Node-RED — Function nodes and context](https://nodered.org/docs/user-guide/writing-functions)

## D. Practice, reset, and evaluate on a separate recording

1. **Practice run.** Start with steady light. Move the lamp gradually to create a rising or falling ramp. Then stop or reverse it. Check one Debug row to verify `targetUptimeMs = issueUptimeMs + 1000`. Confirm that `alignmentErrorMs` lies between −250 and +250.
2. **Evaluation run.** Keep the forecast settings fixed. Click **Reset recording**, start a later recording, and keep the LED in the same fixed state. Aim for at least **30 scored pairs** and include steady light, a gradual ramp, and an abrupt change or reversal. If the cadence is poor, diagnose the input before starting a new evaluation.
3. **Compare both methods.** At the end of the recording, record the final scored row’s sample count, discarded forecasts, and both MAEs. Save the aligned chart. Use one row to show the absolute-error calculations and identify a moment where the trend forecast was worse. If none occurred in the chosen recording, document that result and collect a separate diagnostic run with a reversal.

| Later-recording metric | Trend | Persistence |
|---|---:|---:|
| Matched observations used by both methods | [ ] | [same count] |
| Sum of absolute errors (ADC counts) | [ ] | [ ] |
| Mean absolute error (ADC counts) | [ ] | [ ] |

For a common set of $N$ matched observations, **MAE = sum of absolute errors ÷ $N$**. The scoreboard counts only matched rows. Report the discarded-forecast count separately rather than treating discarded rows as zero error.

## Review questions

1. How does the forecast window differ from the one-second prediction horizon?
2. Why compare forecast times using ESP32 uptime instead of Node-RED arrival times?
3. Why are rejected observations excluded from the MAE for both methods?
4. Describe a row where trend performed poorly. What changed in the light signal relative to the recent slope?

## Checkpoint and submission

Show a scored row with its issue, target, and observation times and both forecast errors. Submit a screenshot of the aligned chart, your later-recording metric table, one worked comparison row, an explanation of a poor trend case, answers to the review questions, and the Node-RED export `SYS301_Lab10_<student-id>.json`. Remove credentials from submitted files.
