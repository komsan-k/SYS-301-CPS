# SYS-301 | Teaching Guide
## Lab 12 — Integrated CPS Demonstration and Verification

**Audience:** Students who have completed the earlier SYS-301 sensing, feedback, dashboard, modeling, prediction, and TinyML labs.  
**Duration:** 120 minutes after model and network setup.  
**Resources:** Lab 7 ESP32, LED and LDR circuit; a Lab 11 `motion_model.h` trained by the team; phyphox; Mosquitto; Node-RED with FlowFuse Dashboard 2.0; Arduino IDE with ESP32 board support and PubSubClient; an opaque card; a controllable ambient light source; and the Lab 12 starter ZIP.

## Learning objectives

By the end of the session, students can:

1. Demonstrate motion-triggered LED operation and local automatic light regulation on one ESP32.
2. Verify control authority after switching modes using the reported mode, observed LED, and measured light.
3. Distinguish an optical-model residual, a one-second forecast error, and stale telemetry.
4. Design repeatable functional and fault tests and support each verdict with evidence.

## Before class

- Check that the team’s generated Lab 11 header follows the feature order `std_mag,rms_step,angle_deg,std_z` and class order `stationary,slow_tilt,shake`. Use a team model already evaluated in Lab 11, and retain its confusion matrix.
- Bring forward the Lab 7 hysteresis thresholds and confirm both are reachable with the current component placement. For the optical test, recheck the Lab 9 OFF/ON means and residual limit at the same steady ambient light level used for the demonstration.
- Set a unique MQTT team namespace. Keep only one live motion-feature publisher and one mode-command flow for the device. Confirm the broker can remain available to Node-RED while the ESP32’s Wi-Fi connection is interrupted. Keep USB Serial connected for local evidence.
- Install FlowFuse Dashboard 2.0, import the starter flow and verify the route `/sys301-lab12/verify`. The flow contains the phone windowing, mode messages, fresh/stale status, optical comparison, and forecast chart.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–12 min | Review control authority, message contracts, and expected behavior on a mode change. | State how each mode gets its LED decision. |
| 12–35 min | Guide firmware upload and broker, phone, and dashboard setup. | Verify reported AUTO, ADC telemetry, and live motion class results. |
| 35–60 min | Run normal-operation tests in both modes and check the ignored control input in each mode. | Complete the first rows of the verification matrix. |
| 60–85 min | Run the optical mismatch and one-second forecast demonstrations under their own test conditions. | Capture prediction, measurement, and a scored forecast pair. |
| 85–107 min | Interrupt Wi-Fi, verify local control in AUTO, and restore telemetry. | Collect Serial and dashboard evidence and verify the resumed mode. |
| 107–120 min | Run checkpoints and the individual quiz. | Defend pass/fail decisions with traces. |

## Teaching notes

### Control authority and mode transitions

| Condition | ESP32 behavior | Evidence |
|---|---|---|
| Boot | AUTO is selected. The LED starts OFF before the automatic controller applies its first decision. | USB Serial and the first telemetry packet. |
| AUTO | A reading below the lower threshold requests ON; a reading above the upper threshold requests OFF. The state holds in the band. TinyML classifications can still be reported. | ADC counts, threshold values, applied LED state, and a class result that does not override AUTO. |
| Entry to MOTION | The LED starts OFF until a valid motion decision is applied. | Requested mode followed by reported mode, and visible LED behavior. |
| MOTION | `shake` turns the LED ON, `slow_tilt` turns it OFF, and `stationary` holds it. Five seconds without a valid motion update forces OFF. | Matched feature/result window IDs, current mode, and applied state. |
| Return to AUTO | The next local control update uses the ADC reading; if the reading is inside the band, the previously applied state holds. | Reported mode and ADC/LED trace. |

The network task runs MQTT and TinyML inference. The local ESP32 control loop owns the LED output. A bounded queue carries mode and inference events to that loop, and a separate one-entry queue holds the latest telemetry snapshot. During network loss, the local loop can continue while Node-RED sees stale telemetry. Node-RED records the requested mode separately from the reported mode, so a displayed request is not sufficient evidence that the device applied it.

### Run three measurements under distinct conditions

- **Optical mismatch:** Keep ambient light steady, use MOTION mode, and load the Lab 9 model coefficients. Use a shake to turn the LED ON, then keep the phone stationary while it continues producing valid windows. Place a card between LED and LDR. Verify that GPIO still reports ON while the measured ADC falls away from the expected plateau and triggers a persistent mismatch. Remove the card before varying ambient light.
- **Forecast:** Hold the LED in a fixed state (MOTION with stationary windows after switching it OFF is convenient). Vary only ambient light. Use the Lab 10 forecast chart and select one matched pair to interpret. The supplied flow resets its forecast segment when the reported mode or LED state changes.
- **Wi-Fi outage:** Switch to AUTO and confirm the reported mode before disconnecting the ESP32 from its dedicated access point. Keep USB power and Serial Monitor connected. Cross both thresholds while the Wi-Fi column reports `down`, confirm the physical LED response, then verify that telemetry becomes fresh after reconnect without the ESP32 rebooting.

The optical comparison asks how far a fresh measurement is from the expected steady light for a reported GPIO state. The forecast estimates a future reading during a fixed-output segment. Staleness indicates missing recent data. Pause optical mismatch testing when testing ambient-light forecasts.

## Checkpoint and marking

The live checkpoint and report together are worth **3%**. The individual quiz is worth **2%**. This is the Lab 12 assessment within the course’s twelve-lab allocation.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Demonstrate both modes, confirm mode selection on the dashboard, and show blocked-light detection and local AUTO control during Wi-Fi loss. | 1.5% |
| Report and files | Submit an expected/observed test matrix, timestamped fault evidence, a forecast pair, exported Node-RED flow, and ESP32 source/model header. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. A `shake` classification arrives while the ESP32 reports AUTO. Which input controls the LED? | The local LDR reading and hysteresis rule. The class result is still available as telemetry. |
| 2. What demonstrates that an ON output had a physical effect? | A visible LED response or a corresponding LDR change under comparable ambient conditions. Firmware GPIO state alone is not optical evidence. |
| 3. During Wi-Fi loss, Node-RED shows stale state. What evidence verifies continued AUTO control? | USB Serial samples with Wi-Fi down, plus LED switching as the local ADC crosses the thresholds. |
| 4. Why reset the forecast segment when the LED changes state? | The new actuator state can abruptly change LDR light; separating segments keeps old-state trend data out of the new fixed-state forecast. |

## References

- [Espressif — Arduino ESP32 ADC API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html)
- [FreeRTOS — xQueueOverwrite](https://html.freertos.org/Documentation/02-Kernel/04-API-references/06-Queues/11-xQueueOverwrite)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
- [FlowFuse Dashboard — Chart widget](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)
