# SYS-301 | Teaching Guide
## Lab 3 — Missing Data and Timeouts in Node-RED

**Audience:** Students who have completed the first two SYS-301 labs.  
**Duration:** 90 minutes.  
**Setup:** Node-RED and a browser. This lab uses one simulated light stream and the core Inject, Change, Switch, Trigger, and Debug nodes.

## Learning objectives

By the end of the session, students can:

1. Explain why a previously received sensor value can become stale.
2. Configure a Trigger node to detect a three-second gap in a stream that normally sends a reading once per second.
3. Simulate a dropout without redeploying the flow and verify recovery after the next accepted reading.
4. Use Debug timestamps to distinguish the reporting interval, the inactivity timeout, and the time the Pause button was pressed.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–10 min | Present a dashboard showing a light reading of 35 and ask whether it can still be trusted after updates stop. | Identify the difference between the value and its freshness. |
| 10–25 min | Draw a timeline for readings one second apart and a three-second timeout. | Predict when the timer expires after the final reading. |
| 25–45 min | Build and demonstrate the Trigger branch, then pause and resume the simulated stream. | Trace which messages arm the timer and which messages report status. |
| 45–70 min | Guide students through setup, verification, and troubleshooting. | Record normal, timeout, and recovery events with timestamps. |
| 70–82 min | Run the practical checkpoint and review report evidence. | Demonstrate a full interruption and recovery, then export the flow. |
| 82–90 min | Administer the individual quiz. | Explain timeout, startup, and recovery behavior. |

## Teaching notes

### A sensor value and its freshness answer different questions

An LDR reading can stay at 35 for several seconds while the light is steady. The stream is healthy as long as fresh readings continue to arrive. If messages stop, the last value may still be displayed, but its age increases. This lab labels the reading stale after three seconds of silence. The timeout detects an interruption in delivery and cannot identify whether the sensor, connection, or application caused it.

### Walk through the flow

| Element | Setting or behavior |
|---|---|
| Simulated sensor | Inject sends numeric payload 35 and topic `sys301/light` every 1 second. |
| Pause/Resume controls | Two manual Inject nodes send Boolean `false` and `true`. A Change node copies the value to `flow.lightEnabled`. |
| Sensor gate | Switch tests `flow.lightEnabled`. Only `is true` passes a sensor reading. Control messages end at the Change node. |
| Online branch | Change copies the reading to `msg.light`, then sets `msg.payload` to the string `online`. |
| Timeout branch | Trigger sends nothing immediately, waits 3 seconds, then sends the string `stale`. **Extend delay if new message arrives** is enabled. |
| Status display | Both branches feed one Debug node. Use the complete-message view and the sidebar timestamps. |

### Explain the timer with a worked example

| Time | Event | Expected behavior |
|---:|---|---|
| 0 s | First accepted reading | Report `online` and arm the timer for 3 s. |
| 1 s | Another accepted reading | Report `online` and move the expiry to 4 s. |
| 2 s | Last accepted reading before Pause | Report `online` and move the expiry to 5 s. |
| 5 s | Three seconds have passed without an accepted reading | Report `stale` once. |
| 8 s | First accepted reading after Resume | Report `online` and arm the timer again. |

Before the first accepted reading, no timer has been armed. On a fresh flow, initialize the gate by clicking **Resume sensor** after deployment. The Debug branch emits `online` for every accepted reading. The Trigger emits one `stale` per uninterrupted gap after the timer has been armed. Pause blocks incoming readings without changing the timer itself. The relevant measurement is the time from the last `online` to `stale`, which may differ from the time since the Pause button was clicked.

### Suggested demonstration and diagnosis

1. Deploy the flow, click Resume, and let at least five readings through. Ask students why the stale event never appears while one-second arrivals continue.
2. Click Pause. Ask students to find the last `online` message and predict the timestamp of the stale event. Wait long enough to verify a single notification.
3. Click Resume. Ask whether clicking Resume or receiving the next accepted reading produces `online`. Trigger one normal simulated reading or wait for the next scheduled one to show the answer.
4. If `stale` appears while data is arriving, inspect the Trigger's delay extension setting and confirm that the Trigger receives the same accepted readings as the online branch. If `stale` never appears after Pause, verify the gate actually stops sensor messages and that at least one accepted reading armed the timer.

## Checkpoint and marking

The checkpoint and report together are worth **3%** of the course grade. The individual quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Demonstrate normal operation, one `stale` after a sustained pause, and `online` on the next accepted reading after resume. | 1.5% |
| Report and flow export | Submit the Lab 3 flow, timestamped Debug evidence, expected and observed results, and the measured last-reading-to-timeout interval. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. What does the Trigger node do when a new reading arrives before the three-second wait expires? | It restarts the three-second wait from the new reading when delay extension is enabled. |
| 2. The last accepted reading was logged at 10:15:21. At approximately what time should Debug report `stale`? | 10:15:24. |
| 3. The simulated sensor keeps sending the same value of 35 each second. Is it stale? | No. Fresh messages continue to arrive even though the value is unchanged. |
| 4. What must happen after Resume before Debug shows `online`? | The next sensor reading must pass the gate and reach the online branch. |

## References

- [Node-RED Cookbook — Trigger a flow when a message is missing](https://cookbook.nodered.org/basic/trigger-timeout)
- [Node-RED — Core nodes](https://nodered.org/docs/user-guide/nodes)
