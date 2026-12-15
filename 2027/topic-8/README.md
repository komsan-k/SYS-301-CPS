# SYS-301 | Teaching Guide
## Lab 8 — Digital Twin I: Live State Synchronization

**Audience:** Students who have completed MQTT actuation, dashboard logging, and the ESP32 LED–LDR feedback lab.  
**Duration:** 120 minutes.  
**Resources:** The Lab 7 ESP32 LED–LDR circuit, Arduino IDE with ESP32 board support and PubSubClient, Node-RED, FlowFuse Dashboard 2.0, and a reachable MQTT broker. The companion manuscript provides a manual-command firmware for this lab.

## Learning objectives

By the end of the session, students can:

1. Represent the lighting module as three separately updated values in Node-RED.
2. Trace an operator request, an ESP32 GPIO state report, and the change measured by the LDR.
3. Timestamp incoming telemetry and distinguish current, stale, and never-observed values.
4. Verify loss of synchronization and its recovery without confusing a last-known value with the current physical state.

## Preparation

- Reuse Lab 7 wiring: external LED on GPIO23 and an LDR voltage divider on GPIO34 for a classic ESP32 DevKit. Confirm that the LDR reading changes when the LED switches under steady ambient light. Keep separate copies of the Lab 7 and Lab 8 sketches.
- Run one flow that publishes commands to a team’s LED topic. During Lab 8, use the supplied manual-command firmware so students can isolate one deliberate ON or OFF request and observe the resulting state and light measurement.
- Provide the broker address and credentials, plus a unique team identifier. For a dropout demo, keep the Node-RED computer and broker running while interrupting only the ESP32’s network link. Use a bench setup where the two ends can be isolated independently. If that is unavailable, briefly power down the ESP32 and document the test as device loss and restart.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–15 min | Introduce the state representation and the three evidence sources. | Classify example values as requested, reported, or measured. |
| 15–35 min | Verify the Lab 7 circuit and prepare the Lab 8 firmware and MQTT nodes. | Verify both incoming topics in Debug. |
| 35–65 min | Demonstrate the twin Function, node context, and timestamp updates. | Build the state view and confirm the three fields update from their own sources. |
| 65–85 min | Trace one manual OFF → ON → OFF trial in stable ambient light. | Record event times and compare the magnitude of the light change. |
| 85–110 min | Interrupt the ESP32 stream, wait for stale flags, and restore the connection. | Capture the last-known values, stale flags, and fresh values after recovery. |
| 110–120 min | Run the checkpoint review and quiz. | Interpret evidence and explain the limits of what has been verified. |

## Teaching notes

### Three entries describe three different observations

| Twin entry | Updated by | Interpretation |
|---|---|---|
| **Requested LED state** | The operator’s local ON/OFF command branch in Node-RED | Last recorded intent. It persists during a telemetry outage. |
| **Applied GPIO state** | The ESP32’s periodic or command-triggered state report | Firmware-reported output. It carries a receipt time and an independent freshness label. |
| **Measured light** | The LDR’s periodic JSON telemetry | ADC counts at the sensor. It carries its own receipt time and freshness label. |

The LED has a digital command and a digital reported state, while optical feedback is measured in ADC counts. Hold ambient lighting steady and compare several readings before and after a command. A state report can update before the next periodic LDR sample. The light reading also depends on the room lighting and placement of the sensor, so it varies even when the reported GPIO state does not. Lab 9 adds a calibrated light-response model and virtual tests to this synchronized state.

### Show how the twin handles silence

The Function stores each latest value and its receipt timestamp in local node context. A 0.5-second tick re-evaluates each telemetry age. The stale threshold is 3 seconds, so the display changes on the next evaluation at or after that age. Each valid message refreshes only its own entry. An entry is **unknown** until its first valid message, **fresh** while its age is less than the threshold, and **stale** at or beyond the threshold. Keep stale values visible as last-known values.

| Event | Requested | Reported GPIO | Measured light |
|---|---|---|---|
| Startup before data | Unknown | Unknown | Unknown |
| Fresh OFF report and light sample arrive | Unchanged | OFF, fresh | Recorded ADC, fresh |
| Operator requests ON | ON is recorded | Keeps its last report until new telemetry arrives | Keeps its last sample until new telemetry arrives |
| Device connection is lost for more than three seconds | Last request remains visible | Last report becomes stale | Last sample becomes stale |
| Device sends new updates after reconnect | Last request remains visible | Fresh when its report arrives | Fresh when its measurement arrives |

The timestamp for each twin field is from the **Node-RED host clock**. The ESP32 also includes its uptime in the light payload for investigation across resets. Uptime and UTC use different time origins. Keep one command in flight for the timing demonstration. A matching periodic report shows the reported state; the lab messages have no command identifier, so a matching value alone cannot establish request-to-report pairing when multiple commands overlap. [Node-RED — Working with messages](https://nodered.org/docs/user-guide/messages) · [Node-RED — Function context](https://nodered.org/docs/user-guide/writing-functions)

### Demonstrate isolation if time allows

Prepare a manual gate on the light branch before testing. With the ESP32 still publishing, close that gate without redeploying so only the light updates stop. Retain the GPIO branch. After three seconds, **Measured light** should become stale while **Applied GPIO state** remains fresh. Restore the branch and wait for the next sample. This makes the distinction between per-field freshness and broker connection status visible.

## Checkpoint and marking

The checkpoint and report together are worth **3%**. The separate quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Show a manual ON/OFF trial, separate reported and measured updates, stale indications on loss, and fresh values after recovery. | 1.5% |
| Report and flow export | Dashboard screenshot, timestamped command/report/light trace, outage and recovery evidence, firmware and Node-RED JSON. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. After an ON request, which value may change before the ESP32 replies? | The requested LED state. The reported GPIO state and measured light update from their respective telemetry. |
| 2. Only the LDR stream stops for more than three seconds. What happens to the two telemetry fields? | The LDR value becomes stale. The GPIO state stays fresh if its reports continue arriving. |
| 3. The dashboard shows ON with a stale indicator. What can you infer? | ON was the most recent report received. There is no recent report establishing the current state. |
| 4. Why can the two telemetry timestamps differ even when both values describe the same device? | State and light are published as separate messages and received or processed at different times. |

## References

- [Node-RED — Working with messages](https://nodered.org/docs/user-guide/messages)
- [Node-RED — Writing Functions and context](https://nodered.org/docs/user-guide/writing-functions)
- [FlowFuse Dashboard — Text widget](https://dashboard.flowfuse.com/nodes/widgets/ui-text.html)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
