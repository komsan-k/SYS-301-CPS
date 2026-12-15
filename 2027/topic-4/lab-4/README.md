# SYS-301 | Lab 4
## Live Smartphone Sensing with phyphox

**Estimated time:** 90 minutes.  
**Requirements:** A phone with phyphox, a computer running Node-RED, a browser, and a trusted local network that permits communication between the two devices.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Retrieve live three-axis acceleration from your phone, calculate its magnitude in Node-RED, and compare the results with the phone flat, stationary on its side, and moving. Use experiment timestamps to explain why a brief motion can be missed between HTTP polls.

```mermaid
flowchart LR
    I["Inject poll"] --> H["HTTP Request"]
    H -->|"GET latest values"| P["phyphox on phone"]
    P -->|"JSON response"| H
    H --> F["Function validate and compute"]
    F --> D["Debug measurements"]
```

## A. Start the phone experiment

1. Connect the phone and the Node-RED computer to a local network where they can communicate directly.
2. In phyphox, select **Raw Sensors → Acceleration with g**. Enable **Remote Access** from the experiment menu and start recording.
3. On the computer, open the exact address displayed by phyphox, including the port if shown. Then open the same address with the following path appended. Remove any extra trailing slash before adding the path.

```text
/get?acc_time&accX&accY&accZ
```

For example, if the app displays `http://192.168.1.23:8080`, the complete URL is:

```text
http://192.168.1.23:8080/get?acc_time&accX&accY&accZ
```

Use your phone’s address in the flow. Look for the top-level `buffer` and `status` objects. The query requests the latest value from each named buffer. [phyphox remote interface](https://phyphox.org/docs/remote-interface/) · [phyphox remote control](https://phyphox.org/remote-control/)

## B. Make one HTTP request from Node-RED

1. Add a tab named **SYS-301 Lab 04**. Place **Inject → HTTP Request → Debug**.
2. In **HTTP Request**, choose method **GET**, paste the complete URL, and set **Return** to **a parsed JSON object**. Set Debug to show `msg.payload`. [Node-RED Cookbook — Get a parsed JSON response](https://cookbook.nodered.org/http/parse-json-response)
3. Deploy, open Debug, and click Inject. Expand one entry. Locate the four arrays at `buffer.acc_time.buffer`, `buffer.accX.buffer`, `buffer.accY.buffer`, and `buffer.accZ.buffer`. Check that `status.measuring` is true.

## C. Validate the response and calculate magnitude

Insert a Function node named **Read acceleration** between HTTP Request and Debug. Paste this code into the Function editor.

```javascript
const response = msg.payload;

if (msg.statusCode !== 200) {
    node.warn("phyphox HTTP status: " + msg.statusCode);
    return null;
}

if (!response || !response.status || response.status.measuring !== true) {
    return null;
}

const buffers = response.buffer || {};
const t_s = latestValue(buffers.acc_time);
const ax_mps2 = latestValue(buffers.accX);
const ay_mps2 = latestValue(buffers.accY);
const az_mps2 = latestValue(buffers.accZ);

if (![t_s, ax_mps2, ay_mps2, az_mps2].every(Number.isFinite)) {
    node.warn("No complete numeric acceleration snapshot");
    return null;
}

msg.topic = "sys301/phyphox/acceleration";
msg.payload = {
    t_s,
    ax_mps2,
    ay_mps2,
    az_mps2,
    magnitude_mps2: Math.hypot(ax_mps2, ay_mps2, az_mps2)
};
return msg;

function latestValue(container) {
    if (!container || !Array.isArray(container.buffer)) {
        return undefined;
    }
    return container.buffer[container.buffer.length - 1];
}
```

Deploy and trigger one request manually. Confirm that Debug shows all five numeric fields. Then set the Inject repeat interval to **0.5 seconds** and deploy. The first successful repeat should display a new snapshot.

## D. Measure and compare

Run each condition for several seconds. For the two stationary tests, wait for the phone to settle before recording a representative entry. For the motion test, move the phone gently back and forth and record an entry from the motion interval.

| Phone condition | Experiment time (s) | x (m/s²) | y (m/s²) | z (m/s²) | Magnitude (m/s²) | Observation |
|---|---:|---:|---:|---:|---:|---|
| Flat and stationary | | | | | | |
| On its side and stationary | | | | | | |
| Moving | | | | | | |

For each stationary orientation, note which axis has the largest **absolute** reading. The signs and dominant axes can differ with orientation. The magnitude should be near 9.81 m/s² when the phone is at rest. [phyphox accelerometer experiment definition](https://github.com/phyphox/phyphox-experiments/blob/master/accelerometer.phyphox)

### Timing and interruption checks

1. Take two consecutive successful Debug entries from one experiment run. Record both `t_s` values and subtract the first from the second. This is the gap between the retrieved snapshots. If both timestamps match, note that those polls retrieved the same experiment time.
2. While polling continues, pause the experiment on the phone. Check whether any **new measurement entries** appear in Debug. Start the experiment again and verify that fresh entries resume.
3. Explain how a brief motion between polls can be recorded by phyphox and still be missed in Node-RED’s latest-value view. [phyphox remote interface](https://phyphox.org/docs/remote-interface/)

## Troubleshooting

| Symptom | What to check |
|---|---|
| The phone address does not open. | Check that Remote Access is enabled, the URL matches the app, and the devices can communicate directly on the local network. |
| Raw JSON works in the browser, but Node-RED reports a connection error. | Check connectivity from the computer running Node-RED. A remote Node-RED host can have different network access from your browser. |
| Debug shows a JSON string. | Set the HTTP Request return type to **a parsed JSON object**, then deploy. |
| The parsed object contains missing acceleration buffers. | Use **Acceleration with g** and verify the exact query names `acc_time`, `accX`, `accY`, and `accZ`. |
| The flow stops printing while the app is open. | Check whether the experiment is paused. Briefly inspect the raw response to see the reported state. |

## Checkpoint and submission

Demonstrate live readings, compare the flat and side orientations, and show the pause/resume check. Submit a short report containing the wired flow screenshot, labeled Debug evidence for the three motion conditions, the completed measurement table, the snapshot-gap calculation, and a brief explanation of missed events. Export the current flow from the Lab 04 tab as `SYS301_Lab04_<student-id>.json`. [Node-RED — Importing and exporting flows](https://nodered.org/docs/user-guide/editor/workspace/import-export)
