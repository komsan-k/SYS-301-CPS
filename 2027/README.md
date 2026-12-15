# SYS-301 — Cyber-Physical Systems

## Course description

Students design, build, and verify systems that connect software to physical processes through sensing, communication, computation, and control. The course uses a smartphone running **phyphox** as a motion sensor, **Node-RED** as the environment for cyber processing, and an **ESP32 with an LED and an LDR** as the physical system. The 12 labs progress from basic flows and MQTT messaging to feedback control, digital twins, short-horizon prediction, and simple TinyML.

**Lab duration** — Allow approximately 90–120 minutes per session.

## Learning outcomes

By the end of the course, students can:

1. Identify sensors, actuators, controllers, and communication paths in a CPS.
2. Acquire timestamped sensor data and distinguish the sensor sampling rate from the network polling rate.
3. Build Node-RED flows that validate, visualize, and log data, and exchange telemetry and commands over HTTP and MQTT.
4. Implement physical feedback with hysteresis and verify that local control continues during a network outage.
5. Synchronize and calibrate a digital twin, compare predicted and measured behavior, and detect discrepancies.
6. Evaluate a simple time-series forecast against a baseline and deploy a small motion classifier on an ESP32.

## Equipment and software

| Item | Role |
|---|---|
| Computer with Node-RED | Flow development, HTTP acquisition, logging, dashboard, digital twin, and forecasting |
| Local Mosquitto broker | MQTT messaging between Node-RED and the ESP32 |
| Smartphone with phyphox | Three-axis acceleration and sensor timestamps |
| ESP32 DevKit, USB cable, and Arduino IDE or PlatformIO | Firmware development, local control, and TinyML inference |
| LED, current-limiting resistor (220–330 Ω), breadboard, and jumper wires | Physical light actuator |
| LDR and voltage-divider resistor | Measurement of light at the physical system |
| Trusted local Wi-Fi network or hotspot | Connectivity among the computer, smartphone, and ESP32 |

## System architecture

| Connection | Data or action |
|---|---|
| Smartphone → Node-RED over HTTP | Timestamped acceleration from phyphox |
| Node-RED → Mosquitto → ESP32 | LED commands, mode selection, threshold settings, or motion features |
| ESP32 → Mosquitto → Node-RED | Applied GPIO state, LDR readings, classifier results, and heartbeat |
| ESP32 → LED → LDR → ESP32 | Physical light feedback for local automatic control |

## 12 laboratory sessions

| Lab | Topic | Practical activity | Checkpoint and report evidence |
|---|---|---|---|
| **1** | First Node-RED flow | Build an **Inject → Change → Debug** flow. Send simulated light readings of 35 and 65 in `msg.payload`, set `msg.topic` to `sys301/light`, and inspect the complete message. | Exported flow and a Debug screenshot showing both fields. |
| **2** | Sensor-based decisions | Use Switch and Change nodes to emit `ON` for numeric readings below 40 and `OFF` at or above 40. | Expected and observed outputs for 25, 39, 40, and 65, with an explanation of the boundary case. |
| **3** | Missing data and timeouts | Emit a simulated sensor reading every second. Use a Trigger node to restart a three-second timeout on each reading. Report `stale` if the timer expires and restore `online` when data resumes. | Timestamped evidence of normal operation, timeout, and recovery. |
| **4** | Live smartphone sensing with phyphox | Open **Acceleration with g**, enable Remote Access, and poll the phone every 0.5 seconds from Node-RED. Request the latest values using `/get?acc_time&accX&accY&accZ`. Parse the JSON and compute acceleration magnitude with `Math.hypot(ax, ay, az)`. Compare the phone flat, on its side, and moving. | Labeled readings under all three conditions and an explanation of why an event can occur between polls. |
| **5** | MQTT control of a physical LED | Publish manual ON and OFF commands to an MQTT command topic, such as `sys301/team01/led/cmd`. Have the ESP32 publish its applied GPIO state to `sys301/team01/led/state`. Then use phone motion to trigger ON and a quiet-period timer to trigger OFF. | A trace comparing manual and motion-triggered commands, reported GPIO state, and observed LED behavior. |
| **6** | Dashboard and time-series logging | Display acceleration, LED state, and connection status. Store timestamped readings, commands, and acknowledgments in a CSV log. | Dashboard screenshot and a CSV excerpt tracing one event from sensor reading to actuator acknowledgment. |
| **7** | Physical feedback and hysteresis | Position the LDR so that it senses light from the LED. Map the LDR reading so larger values represent brighter conditions. Program the ESP32 to switch ON below a lower threshold, switch OFF above an upper threshold, and hold its state between thresholds. Monitor the loop in Node-RED. | A trace showing the measured light, both thresholds, and LED state. Include a Wi-Fi outage test of local control. |
| **8** | Digital twin I — Live state synchronization | Represent the lighting module in Node-RED. Track requested LED state, applied GPIO state, and LDR-measured light separately. Show telemetry timestamps and mark stale data. | A trace of a command, reported state, measured response, and disconnect/reconnect behavior. |
| **9** | Digital twin II — Modeling and virtual testing | Calibrate a simple light-response model from LED-on and LED-off readings in steady ambient light. Run a fresh switching sequence in the model and on the hardware. Cover the LED to introduce a discrepancy while the GPIO still reports ON. | Predicted and measured traces, with evidence that the flow flags a persistent mismatch. |
| **10** | CPS prediction — One-second light forecast | Hold the LED at a fixed state and vary ambient light. Use the recent trend to forecast the LDR reading one second ahead. Compare with a persistence baseline that carries the latest reading forward. | Time-aligned forecasts and mean absolute error for both methods on a later recording. Explain one case where the trend forecast performed poorly. |
| **11** | Simple TinyML — Motion classification on ESP32 | Collect labeled phyphox recordings of **stationary**, **slow tilt**, and **shake**. Retrieve new timestamped samples in batches for motion windows. Extract four features in Node-RED, train a small **4–8–3** neural network on the computer, and transfer its weights to ESP32 firmware. Send live feature vectors to the ESP32 over MQTT for inference. | A confusion matrix from a separate recording session and a trace from a sensor window to the classifier result. |
| **12** | Integrated CPS demonstration and verification | Demonstrate **motion mode**, where the ESP32 classifier drives the LED, and **automatic mode**, where the ESP32 uses LDR feedback to regulate light. Display the twin state and the forecast in Node-RED. Test mode changes, a blocked light path, and a network outage. | Live demonstration, exported flow, ESP32 source code, and a test matrix with expected and observed behavior. |

For the four-feature classifier in Lab 11, use acceleration-magnitude variation, RMS change between consecutive acceleration vectors, change in direction between the first and last vectors, and variation on the phone’s z-axis. Keep the feature order and scaling consistent between training and live inference.

## Course evaluation

Each lab is worth **5% of the final grade**. The checkpoint and lab report together account for **3%**, and the lab quiz accounts for **2%**.

| Assessment | Calculation | Final grade weight |
|---|---:|---:|
| Lab checkpoints and reports | 12 × 3% | 36% |
| Lab quizzes | 12 × 2% | 24% |
| Coursera — *Cyber-Physical Systems: Modeling and Simulation* | One course completion | 30% |
| Mini-project — demonstration and report | One project | 10% |
| **Total** | | **100%** |

### Lab checkpoint and report

Demonstrate the required functions and submit a short report. Include the objective, the relevant flow or circuit, the test procedure, and evidence of the observed result. Include the exported Node-RED flow and ESP32 source when the lab uses them.

### Lab quiz

Complete a short quiz on the lab concepts and use the observed system behavior to justify your answers. Questions can ask students to trace a Node-RED message, interpret a sensor plot, explain a timeout, or predict a controller response.

### Coursera

Complete *Cyber-Physical Systems: Modeling and Simulation* and submit the completion certificate through the LMS. [Coursera course](https://www.coursera.org/programs/artificial-intelligence-and-system-eng-65etz/learn/cyber-physical-systems-1?source=search)

### Mini-project

Demonstrate a working CPS prototype and submit a report describing the physical process, sensing and actuation, software architecture, and verification results. The integrated system from Lab 12 can serve as a reference or starting point. In the demonstration, show the system responding to a physical input and verify the resulting action with an observation or measurement. The demonstration and report together are worth **10%**.

## Technical references

- [Node-RED documentation](https://nodered.org/docs/)
- [phyphox remote interface](https://phyphox.org/docs/remote-interface/)
- [Eclipse Mosquitto documentation](https://mosquitto.org/documentation/)
