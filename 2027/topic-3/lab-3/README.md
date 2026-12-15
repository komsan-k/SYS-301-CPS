# SYS-301 | Lab 3
## Missing Data and Timeouts in Node-RED

**Estimated time:** 90 minutes.  
**Requirements:** A computer with Node-RED running and a browser.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Build a flow that monitors a simulated light sensor. It reports `online` when a reading arrives, reports `stale` approximately three seconds after readings stop, and returns to `online` on the first new reading.

## Background

In a CPS, a dashboard can retain a reading after the sensor stops updating. A timeout lets the application flag that the reading is too old for the intended use. A reading that stays at 35 can still be fresh if a new message arrives each second. In this lab the nominal update interval is **1 second**, and the timeout is **3 seconds from the last accepted reading**.

```mermaid
flowchart TD
    A["Inject light every 1 s"] --> C["Switch allow when enabled"]
    B["Pause and Resume controls"] --> G["Change set the flow flag"]
    G -.-> C
    C --> D["Change report online"]
    C --> E["Trigger report stale after 3 s"]
    D --> F["Debug complete message"]
    E --> F
```

The dotted arrow shows that the Switch reads the flag from flow context, a variable shared by nodes on the tab. Leave this connection unwired in the editor. Wiring the control messages into the sensor path would make a button press look like a sensor update.

## Procedure

### A. Create the simulated stream and controls

1. Add a tab named **SYS-301 Lab 03**. Add an Inject node called **Light every 1 s**. Set `msg.payload` to the **number** 35, set `msg.topic` to the **string** `sys301/light`, and configure **Repeat** as an interval of 1 second.
2. Add two manually triggered Inject nodes named **Pause sensor** and **Resume sensor**. Set their payload types to **Boolean**, with values `false` and `true` respectively.
3. Wire both controls into one Change node named **Set sensor enabled**. Add a **Set** rule. Select the `flow.` scope and enter `lightEnabled` as the target. For the value, select the `msg.` type and enter `payload`. Leave the Change output unwired.
4. Wire **Light every 1 s** to a Switch node named **Allow enabled sensor**. Set its property to `flow.lightEnabled` by selecting the `flow.` scope and entering `lightEnabled`. Add one rule, **is true**.

### B. Add the status branches

Wire the Switch output to **both** the Change and Trigger nodes below.

| Node | Configuration |
|---|---|
| Change — Report online | First set `msg.light` to the value of `msg.payload` using the `msg.` value type. Then set `msg.payload` to the **string** `online`. |
| Trigger — Detect stale | Set **Send** to the option that sends nothing. Set the wait to **3 seconds**, and set **then send** to the **string** `stale`. Enable **extend delay if new message arrives**. Use one timer for the incoming stream and leave repeat output disabled. |
| Debug — Sensor status | Connect both branches to this node. Set the output to **complete msg object** and open the Debug sidebar. |

Deploy the flow and click **Resume sensor**. Wait for the next scheduled reading. The online message should show `payload: "online"` and `light: 35`. The stale message reports the timeout; it contains no new light measurement.

### C. Run the tests

Keep the flow deployed throughout the tests. Use the Pause and Resume buttons to change the gate.

| Test | Action | Expected result | Actual result |
|---|---|---|---|
| Normal | Click Resume and observe at least five readings. | Approximately one `online` message per second and no `stale` message. | |
| Timeout | Click Pause after receiving readings. Keep the stream paused for at least six seconds. | One `stale` message about three seconds after the last `online` message. | |
| Recovery | Click Resume and wait for the next reading. | The next accepted reading produces `online` with the numeric value 35. | |
| Repeat outage | After recovery, click Pause again and wait for the timeout. | A second outage produces its own `stale` message. | |

Record the timestamps from the first outage and its recovery:

| Event | Debug timestamp |
|---|---|
| Last `online` before the first outage | [Record time.] |
| First `stale` notification | [Record time.] |
| First `online` after Resume | [Record time.] |

Subtract the time of the last `online` message from the first `stale` timestamp. Report the difference using the precision shown in Debug. The Pause button time is separate because it can fall between two scheduled readings.

## Troubleshooting

| Symptom | What to check |
|---|---|
| No readings appear after Deploy. | Click Resume. Check that the control payload is Boolean `true`, the Change target is in the `flow.` scope, and Debug is enabled. |
| `stale` appears during normal one-second updates. | Enable delay extension. Verify that the accepted sensor messages go to both branches. |
| No `stale` appears after Pause. | Confirm at least one reading reached the Trigger before you paused. Check that Pause sets a Boolean `false` and the sensor gate only accepts true. |
| `stale` repeats during one uninterrupted outage. | Check that the Trigger is configured for a single delayed output, with repeating output disabled. |
| The reading is missing from the online message. | Copy the numeric payload to `msg.light` before changing the payload to the string `online`. Expand the complete message in Debug. |

## Review questions

1. Why can several consecutive readings of 35 still indicate a healthy stream?
2. What happens to the timer when another reading arrives two seconds after the previous one?
3. Why is the timeout measured from the last accepted reading instead of the Pause button press?
4. What does a stale notification tell you about data availability? What additional evidence would help you identify the cause of the outage?

## Checkpoint and submission

Demonstrate normal operation, a sustained pause, and recovery. Show the Debug timestamps for the last reading and the stale message. Submit a short report containing the objective, a screenshot of the wired flow, the test and timestamp tables, Debug evidence of the three phases, and your review answers. Export the **current flow** from the Lab 03 tab and submit it as `SYS301_Lab03_<student-id>.json`.

## References

- [Node-RED Cookbook — Trigger a flow when a message is missing](https://cookbook.nodered.org/basic/trigger-timeout)
- [Node-RED — Importing and exporting flows](https://nodered.org/docs/user-guide/editor/workspace/import-export)
