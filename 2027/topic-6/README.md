# SYS-301 | Teaching Guide
## Lab 6 — Dashboard and Time-Series Logging

**Audience:** Students who have completed Live Smartphone Sensing (Lab 4) and MQTT Control of a Physical LED (Lab 5).  
**Duration:** 120 minutes.  
**Resources:** Node-RED, FlowFuse Dashboard 2.0, the working Lab 5 flow and ESP32 firmware, Mosquitto, and a smartphone with phyphox. Students need a writable folder on the computer running Node-RED.

## Learning objectives

By the end of the session, students can:

1. Plot live acceleration magnitude and display firmware-reported LED state in a dashboard.
2. Distinguish the freshness of phone readings from the Node-RED MQTT subscription’s connection status.
3. Log measurements, commands, and state reports in a CSV file using one Node-RED clock.
4. Reconstruct a motion-to-LED event and estimate the time from command dispatch to receipt of the ESP32 state report.

## Before class

- Keep a working copy of the Lab 5 flow. Confirm that manual commands operate the LED, and that the Lab 4 **Read acceleration** output is available. The standalone Lab 5 flow includes that node and the phone request.
- Confirm that students can install or already have the **FlowFuse Dashboard 2.0** palette package, `@flowfuse/node-red-dashboard`. Use the widgets from this package throughout the session. [FlowFuse Dashboard — Getting Started](https://dashboard.flowfuse.com/getting-started.html)
- Prepare a fresh CSV file for a demonstration. Make sure the Node-RED process can append to the chosen file. In a hosted setup, the file path belongs to the host running Node-RED.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–15 min | Open Lab 5. Identify the acceleration, outgoing command, and incoming state streams. | Point to the node supplying each stream and predict its payload type. |
| 15–40 min | Build a dashboard page with a time-series chart and three status values. | Display the live chart and LED state. |
| 40–60 min | Connect the Lab 3 timeout pattern and a scoped Node-RED Status node. | Pause and resume phyphox, and compare phone-data freshness with MQTT connection status. |
| 60–85 min | Demonstrate the event labels, one CSV formatter, and one append-only file node. | Collect a short log with measurement, command, and state rows. |
| 85–110 min | Run an isolated motion trial. Read an example CSV excerpt and calculate an interval. | Reconstruct a motion-driven ON event and verify the later OFF. |
| 110–120 min | Run the checkpoint review and quiz. | Explain what each status and timestamp represents. |

## Teaching notes

### Use the dashboard to answer four questions

| Dashboard widget | Input | Question |
|---|---|---|
| Acceleration magnitude chart | Numeric `magnitude_mps2` from validated phyphox snapshots | What acceleration magnitude did Node-RED receive over time? |
| Reported LED state | ON/OFF payload from the ESP32 state topic | What GPIO state did the ESP32 last report? |
| Phone data | Per-reading `online` status and `stale` after three seconds without a usable reading | Are accepted phone readings still arriving? |
| MQTT connection | Status of the Node-RED MQTT In node that subscribes to ESP32 state | What is the connection status of this Node-RED client to the broker? |

Pause the phone while leaving MQTT connected. The chart stops receiving points, and the phone status becomes stale. The previous LED report can remain on screen. Disconnect the ESP32 while leaving Node-RED and Mosquitto running to illustrate that Node-RED may still show a broker connection. Lab 5 does not publish a periodic ESP32 heartbeat, so the dashboard cannot infer the ESP32’s current online status from its last state report. [Node-RED — Node status](https://nodered.org/docs/creating-nodes/status) · [Node-RED Cookbook — Trigger a timeout](https://cookbook.nodered.org/basic/trigger-timeout)

### Reconstruct an event using the CSV

For the class exercise, log all rows with a UTC timestamp from the Node-RED process. Preserve the phone experiment time separately on samples. Use three event labels so `ON` in a command row can be distinguished from `ON` in a state row.

```csv
utc,event,value,unit,experiment_s
2026-01-12T03:15:00.210Z,sample,12.4,m/s2,6.25
2026-01-12T03:15:00.211Z,command,ON,,
2026-01-12T03:15:00.240Z,state,ON,,
```

This illustration gives **29 ms** between the logged command and the matching state in an isolated trial. The number includes the MQTT path and processing in both directions. It is a Node-RED observation of the request and report. It does not tell us when the LED first emitted light or prove pairing during overlapping commands. The firmware carries no command ID, so ask students to keep manual buttons idle and use a single trial when choosing the pair. The Trigger measures three seconds from the last **detected** motion event. That interval is distinct from command-to-state time and from the phone’s own experiment time.

### Demonstration sequence

1. Verify manual ON/OFF and show incoming MQTT state in the dashboard.
2. Enable phone polling, then pause the experiment. Wait for the stale status, resume, and verify the chart and phone status recover.
3. With manual controls idle, make one short motion that the flow detects and hold the phone still. Note the matched ON command and ON state, then the later OFF command and state.
4. Read the CSV. Ask students to find the sample indicating motion and compute the difference between the two UTC timestamps in the ON command/state pair.

## Checkpoint and marking

The practical checkpoint and report together are worth **3%**. The individual quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Dashboard shows live acceleration, LED state, phone freshness, and MQTT connection. Student demonstrates pause and recovery. | 1.5% |
| Report and flow export | Screenshot, exported flow, CSV excerpt from an isolated motion trial, command-to-state calculation, and interpretation. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Why include an event column when both an outgoing message and an incoming report can contain ON? | To identify whether the row describes a requested action or a report of the applied GPIO state. |
| 2. The phone is paused and the MQTT widget still shows connected. What should the phone freshness widget show after three seconds? | Stale. The phone stream and the broker connection are monitored independently. |
| 3. The command is logged at 03:15:00.211Z and the state at 03:15:00.240Z. What interval was observed? | 29 ms from command observation to state report reception at Node-RED. |
| 4. Why retain both UTC and the experiment time on each measurement row? | UTC lets Node-RED measurements, commands, and state reports be compared. Experiment time records the sample’s position in the phone’s run. |

## References

- [FlowFuse Dashboard — Time-series charts](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)
- [FlowFuse Dashboard — Text widget](https://dashboard.flowfuse.com/nodes/widgets/ui-text.html)
- [Node-RED — Debug sidebar](https://nodered.org/docs/user-guide/editor/sidebar/debug)
