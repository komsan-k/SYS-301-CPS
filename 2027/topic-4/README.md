# SYS-301 | Teaching Guide
## Lab 4 — Live Smartphone Sensing with phyphox

**Audience:** Students who have built basic Node-RED flows and tested a missing-data timeout.  
**Duration:** 90 minutes.  
**Setup:** One smartphone running phyphox per group, a computer running Node-RED, and a trusted local network that allows the computer and phone to communicate directly. Use the companion student manuscript for the Function node code.

## Learning objectives

By the end of the session, students can:

1. Identify the smartphone as the sensor host and Node-RED as the HTTP client.
2. Retrieve and interpret timestamped three-axis acceleration from phyphox.
3. Calculate acceleration magnitude and explain what changes when a stationary phone is turned onto its side.
4. Distinguish the phone’s experiment clock, the Node-RED polling interval, and the timing of sensor samples.
5. Use Debug to verify that a paused experiment or unusable HTTP response produces no new measurement output.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–10 min | Recall how Inject simulated a measurement in Lab 3. Introduce the phone as the source of live measurements and Inject as the scheduler. | Identify which device hosts the sensor and which initiates the HTTP request. |
| 10–25 min | Open **Acceleration with g**, enable Remote Access, and show the response in a computer browser. | Confirm connectivity and locate an axis buffer and the experiment time buffer. |
| 25–45 min | Build a single-request Node-RED flow. Examine the raw response, then add the Function node. | Retrieve one measurement and identify the time, three axis values, and magnitude. |
| 45–70 min | Enable half-second polling. Demonstrate flat, side, and controlled hand motion conditions. | Collect observations and compare two successive experiment timestamps. |
| 70–82 min | Run the checkpoint and briefly pause acquisition on the phone. | Demonstrate live readings, interpret the axis change, and show recovery after the experiment resumes. |
| 82–90 min | Administer the individual quiz. | Explain magnitude, polling, and data availability. |

## Before class

- Run a browser check from the computer that will host Node-RED. Enter the exact address shown by phyphox, including the port if displayed, then try its `/get` endpoint. On a shared setup, confirm the **Node-RED host** can reach each phone it must poll. Some campus networks isolate Wi-Fi clients. Use a lab network that permits direct communication or an approved hotspot. The phyphox remote interface uses plain HTTP, so keep it within the trusted local network. [phyphox remote control](https://phyphox.org/remote-control/) · [phyphox FAQ](https://phyphox.org/faq/)
- Leave repeating Inject disabled until a manual request succeeds. Start the experiment in the app before expecting new data.

## Teaching notes

### Follow one request from the scheduler to Debug

| Stage | What students should see |
|---|---|
| Inject | A manual click initiates one request. The optional repeat setting initiates a request every 0.5 s. |
| HTTP Request | GET `/get?acc_time&accX&accY&accZ` on the phone. Select **a parsed JSON object** as the return type. |
| Function | Check the HTTP status and experiment state, then recover the available numeric values and calculate magnitude. |
| Debug | Display `t_s`, `ax_mps2`, `ay_mps2`, `az_mps2`, and `magnitude_mps2` in `msg.payload`. |

The built-in experiment exposes the axis buffers `accX`, `accY`, and `accZ`, and the experiment-time buffer `acc_time`. The query retrieves the latest value from each requested buffer. In the response, the sample array for a field such as `accX` is at `msg.payload.buffer.accX.buffer`. [phyphox remote interface](https://phyphox.org/docs/remote-interface/) · [Accelerometer experiment definition](https://github.com/phyphox/phyphox-experiments/blob/master/accelerometer.phyphox)

### Interpret the measurements

Use the vector magnitude, calculated as the square root of the sum of the three squared axis readings. If one axis is 9.8 m/s² and the other two are near zero, the magnitude is about 9.8 m/s². Turning a resting phone onto its side changes which axis carries most of the reading. The stationary magnitude remains close to 9.81 m/s². During motion, both the axes and magnitude may change. Ask students to compare settled orientations after the transient from rotating the phone. [phyphox accelerometer experiment](https://github.com/phyphox/phyphox-experiments/blob/master/accelerometer.phyphox)

### Explain the two time scales

A 0.5-second interval schedules approximately two HTTP requests per second. The phone measures acceleration on its own schedule, and the endpoint returns only the latest values. A brief event between successful polls may therefore be missed by Node-RED even if phyphox recorded it. Have students subtract consecutive `t_s` values from the same run to estimate the time between **retrieved snapshots**. That difference does not establish the phone’s underlying sample interval. The Debug sidebar’s wall-clock time is separate from the experiment time reported in `t_s`. [phyphox remote interface](https://phyphox.org/docs/remote-interface/)

### Connect to Lab 3

Pause the experiment while leaving remote access enabled. The Function should emit no new measurements while the returned experiment status is paused. Previously displayed Debug entries can remain visible. Ask students which point in the flow should drive a freshness timer if they reuse Lab 3. Feed it from the validated measurement output so a successful HTTP response without a usable measurement does not reset the timer.

## Checkpoint and marking

The live checkpoint and report together are worth **3%**. The individual quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Show live acceleration, compare flat and side orientations, and verify output stops when the experiment is paused and returns after resuming. | 1.5% |
| Report and flow export | Submit the Lab 4 flow, labeled readings for flat, side, and moving conditions, a snapshot-time calculation, and a short explanation of polling limitations. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Which device provides the HTTP endpoint and which component sends the GET request? | The phone running phyphox hosts the endpoint. Node-RED sends the GET request. |
| 2. Why can the three axis readings change while the magnitude stays near 9.81 m/s² when the phone is turned and held still? | The phone axes rotate relative to gravity, changing the components of the stationary reading while leaving its magnitude approximately constant. |
| 3. What does polling every 0.5 s tell you about the phone’s accelerometer sample rate? | It tells you the intended HTTP request rate, about two requests per second. The phone samples independently. |
| 4. Why should a valid HTTP response with the experiment paused produce no new measurement output? | The response can still contain previously recorded values. The experiment status shows it is no longer measuring. |

## References

- [phyphox remote interface](https://phyphox.org/docs/remote-interface/)
- [Node-RED Cookbook — Get a parsed JSON response](https://cookbook.nodered.org/http/parse-json-response)
