# SYS-301 | Lab 6
## Dashboard and Time-Series Logging

**Estimated time:** 120 minutes.  
**Requirements:** A working Lab 5 Node-RED flow and ESP32-controlled LED, a Mosquitto broker, a phone running phyphox, and **FlowFuse Dashboard 2.0**. You also need a folder where the Node-RED process can write a file.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Display live acceleration, the last ESP32-reported LED state, phone-data freshness, and MQTT connection status. Log measurements, commands, and state reports to one CSV file, then use the timestamps to reconstruct a motion-triggered LED event.

## A. Prepare the flow and the dashboard

1. Export a backup of your Lab 5 flow. Work on one running copy so two flows do not control the same LED. You can add the Lab 6 nodes directly to your working Lab 5 tab and rename it **SYS-301 Lab 06**. Confirm that manual ON/OFF works and that the **Read acceleration** Function produces the numeric field `msg.payload.magnitude_mps2`. If your live phone acquisition is on a separate tab, use the same Link nodes as Lab 5 to bring the validated measurement into the working tab.
2. If Dashboard 2.0 is missing, use **Menu → Manage palette → Install** to find and install `@flowfuse/node-red-dashboard`. Add a dashboard base at `/dashboard`, a page named **Lab 06** with path `/lab06`, and a group named **CPS Monitor**. Put all four widgets below in that group. [FlowFuse Dashboard — Getting Started](https://dashboard.flowfuse.com/getting-started.html)

| Widget | Label | Input |
|---|---|---|
| `ui-chart` | Acceleration magnitude (m/s²) | Numeric `msg.payload` from the chart-only branch |
| `ui-text` | Reported LED state | `msg.payload` from the ESP32’s MQTT state subscription |
| `ui-text` | Phone data | `online` or `stale` from the freshness branches |
| `ui-text` | MQTT connection | `msg.payload` copied from the selected MQTT In node’s status |

3. For the chart branch only, add a Change node after **Read acceleration** that sets `msg.payload` to the message property `payload.magnitude_mps2`. Wire this branch to `ui-chart`. Choose **Line**, set the X-axis type to **Timescale**, and use **Append**. Leave the X and Y value mappings blank for a numeric payload. The chart uses its current time for X and the magnitude for Y. Leave the original measurement object available to the motion and logging branches. [FlowFuse Dashboard — Time-series charts](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)
4. Wire **Subscribe to LED state** from Lab 5 to the **Reported LED state** text widget. Set the text widget’s Value to `msg.payload`. [FlowFuse Dashboard — Text widget](https://dashboard.flowfuse.com/nodes/widgets/ui-text.html)

## B. Show freshness and connection status

1. Fan the validated **Read acceleration** output into two branches. One branch uses a Change node to set `msg.payload` to the string `online`. The other uses a Trigger that sends nothing immediately and sends the string `stale` after **3 seconds**, with **extend delay if new message arrives** enabled. Wire both branches to **Phone data**. The first valid reading starts the timer. [Node-RED Cookbook — Trigger a timeout](https://cookbook.nodered.org/basic/trigger-timeout)
2. Add a core **Status** node and scope it only to **Subscribe to LED state**, the MQTT In node. Add a Change node after Status that sets `msg.payload` to the message property `status.text`. Wire it to **MQTT connection**. A status appears after the selected node emits an update. [Node-RED — Node status](https://nodered.org/docs/creating-nodes/status)
3. Deploy and open your dashboard. For a local setup with the paths above, use `http://localhost:1880/dashboard/lab06` or use the open-dashboard control in the Dashboard sidebar. Enable the Lab 4 phone polling if it is not already running, and send a manual LED command. Then pause phyphox for at least five seconds while leaving the broker connected. Record what changes, then resume the experiment.

## C. Append timestamped events to CSV

Create a **new** file named `SYS301_Lab06_<student-id>.csv` (replace `<student-id>` with your ID) in a writable folder on the Node-RED host. Add the following header as the first line and end it with a newline before deploying the logging branches.

```csv
utc,event,value,unit,experiment_s
```

Use three Change nodes to set `msg.event` to the indicated **string**. These are parallel logging branches, so do not insert the formatter in the MQTT publish path.

| Signal to tap | `msg.event` | What the formatter will record |
|---|---|---|
| **Read acceleration** output, before any display conversion | `sample` | Acceleration magnitude, unit, and phone experiment time `t_s` |
| Outputs feeding **Publish LED command**: Manual ON, Manual OFF, Motion ON, and Quiet timeout | `command` | The outgoing ON or OFF payload |
| **Subscribe to LED state** output | `state` | The incoming ON or OFF report |

Wire all three Change nodes to a Function node named **Format CSV row**. Use this code:

```javascript
let value;
let unit = "";
let experimentTime = "";

if (msg.event === "sample") {
    const snapshot = msg.payload;
    if (!snapshot ||
        !Number.isFinite(snapshot.magnitude_mps2) ||
        !Number.isFinite(snapshot.t_s)) {
        return null;
    }
    value = snapshot.magnitude_mps2;
    unit = "m/s2";
    experimentTime = snapshot.t_s;
} else if (msg.event === "command" || msg.event === "state") {
    if (msg.payload !== "ON" && msg.payload !== "OFF") {
        return null;
    }
    value = msg.payload;
} else {
    return null;
}

const utc = new Date().toISOString();
msg.payload = [utc, msg.event, value, unit, experimentTime].join(",");
return msg;
```

Wire the formatter to a core **write file** node. Set **Filename** to the full path of your new file, set **Action** to **append to file**, and enable **Add newline to each payload**. The formatter produces one CSV row for each event, and the file node terminates each row. Deploy and check that the file grows when data arrives. If the ESP32 state payload reaches the dashboard but is missing from the CSV, check that MQTT In outputs the strings `ON` and `OFF`. [Node-RED — File node settings](https://github.com/node-red/node-red/blob/main/packages/node_modules/%40node-red/nodes/locales/en-US/messages.json)

## D. Reconstruct a motion-to-LED event

1. Confirm that all three row types appear. Keep the manual controls idle during the motion test. Move the phone briefly enough to produce one detected burst, then hold it still until the LED turns off.
2. Find a logged sample from the motion burst, an ON command, and the corresponding ON state report. Compare the state report with what you observed at the LED. Find the later timed OFF and its state report as well.
3. Use the UTC timestamps to calculate **state report time − command time** for a clear ON pair. UTC stamps come from Node-RED when it processes each logging message. The `experiment_s` field is relative to the phone’s experiment. It should not be subtracted from a UTC timestamp. For a repeated burst, choose a pair you can identify from the isolated test. If replies are ambiguous, repeat the test with fewer motion events.
4. Record your observed results.

| Check | Expected behavior | Observation / evidence |
|---|---|---|
| Normal operation | Chart updates, phone shows online, and LED state updates on commands. | [ ] |
| Phone paused | No new chart points; after about 3 s phone shows stale while MQTT can stay connected. | [ ] |
| Phone resumed | New chart points appear and phone returns to online. | [ ] |
| Isolated motion trial | CSV contains a motion sample, ON command and report, then later OFF command and report. | [ ] |
| ON command-to-state interval | Difference between the two matching UTC timestamps. | [ ] ms |

## Review questions

1. Why do you need separate `command` and `state` labels if both can carry `ON`?
2. What does the MQTT connection widget tell you when phone readings stop? What does the phone-data widget tell you?
3. What parts of the system are reflected in the measured command-to-state interval?
4. Why are UTC and phone experiment time stored in separate columns?

## Checkpoint and submission

Show the dashboard and pause/resume behavior. Submit a screenshot, your completed check table, a short CSV excerpt showing the isolated event, your timing calculation, and answers to the review questions. Export the working flow as `SYS301_Lab06_<student-id>.json`. If the lab spans tabs, include the relevant acquisition and link nodes. Replace saved credentials with placeholders in the submitted files.
