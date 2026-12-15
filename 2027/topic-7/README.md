# SYS-301 | Teaching Guide
## Lab 7 — Physical Feedback and Hysteresis

**Audience:** Students who have used an ESP32 LED and monitored MQTT data in Node-RED.  
**Duration:** 120 minutes.  
**Resources:** Classic ESP32 DevKit, LED, 220–330 Ω LED resistor, LDR, 10 kΩ divider resistor, breadboard, a small external light source, USB cable, a local MQTT broker, and Node-RED. Use the companion manuscript for the Arduino sketch and dashboard setup.

## Learning objectives

By the end of the session, students can:

1. Identify the controller, actuator, physical process, and sensor in a closed feedback loop.
2. Wire and characterize an LDR voltage divider whose ADC count increases with light.
3. Explain and verify the two thresholds and the memory of the previous LED state.
4. Select thresholds using measurements with the LED both on and off.
5. Verify local control during Wi-Fi loss and distinguish a telemetry gap from a control failure.

**Bench setup** — The student sketch uses GPIO23 for the LED and GPIO34 (ADC1) for the LDR on the classic ESP32.

## Lesson plan

| Time | Teaching activity | Student activity |
|---|---|---|
| 0–15 min | Trace the physical feedback path and introduce the two-threshold rule. | Predict the LED state for a sequence of readings. |
| 15–40 min | Demonstrate the divider and check optical coupling from LED to LDR. | Measure dark and bright conditions with the LED forced ON and OFF. |
| 40–60 min | Explain threshold selection using the LED-induced change and sensor variation. | Choose, justify, and program lower and upper thresholds. |
| 60–90 min | Verify switching, state retention in the band, and Node-RED telemetry. | Capture a trace of ADC count, thresholds, and state. |
| 90–110 min | Interrupt a dedicated Wi-Fi link while keeping the ESP32 powered. | Record evidence that local switching continues and telemetry resumes. |
| 110–120 min | Review the checkpoint and administer the quiz. | Explain one observed transition and one hold condition. |

## Teaching notes

### First, show the effect of the actuator on its own sensor

The ESP32 reads the LDR and drives the LED; the LED changes the light seen by that same LDR. Keep the ambient lighting fixed and change only the LED state in calibration mode. Ask students to show that the resulting ADC change exceeds ordinary reading variation. If the change is hard to see, adjust distance or aim. If the LED jumps the reading across both thresholds, reduce the optical coupling or widen the band. Use an external lamp or a partly covering card to vary ambient light while leaving the LED-to-LDR path open.

### Specify the threshold rule

For an ADC count $x$, let $L$ be the lower threshold and $H$ the upper threshold, with $L < H$.

| Condition | Next LED state |
|---|---|
| $x < L$ | ON |
| $L \le x \le H$ | Keep the previous state |
| $x > H$ | OFF |

Start with the LED OFF at boot. For $L=1200$ and $H=1900$, the following readings are an illustrative exercise, not calibration data.

| Reading (ADC counts) | 1500 | 1100 | 1200 | 1500 | 1900 | 2000 | 1500 |
|---|---:|---:|---:|---:|---:|---:|---:|
| LED state after the reading | OFF | ON | ON | ON | ON | OFF | OFF |

Ask why 1500 appears with both ON and OFF. Within the band, the next output depends on the previous state. Equality at either boundary also preserves the previous state.

### Choose thresholds that work with the physical setup

Use four steady measurements and observe their ranges:

| Ambient condition | LED forced OFF (illustrative ADC count) | LED forced ON (illustrative ADC count) |
|---|---:|---:|
| Dim | 900 | 1300 |
| Bright | 2350 | 2700 |

With the example thresholds, the dim condition turns the LED on from 900 and the resulting reading of 1300 holds it on. The bright condition turns it off from 2700 and the resulting 2350 holds it off. An important design check is the step imposed by the LED itself. If it spans the entire band under steady ambient light, turning the LED on can trigger OFF at the next sample and turning it off can trigger ON again. Choose a band wider than the largest observed LED-induced step near the switching region, with allowance for measurement variation. Verify both directions on the bench because two endpoint measurements alone cannot guarantee stability throughout the operating range.

### Explain what continues during a network outage

The Arduino loop samples and switches locally. A separate FreeRTOS task publishes periodic MQTT snapshots from a one-entry queue. During a network outage the queue retains only the latest snapshot, so Node-RED shows a gap and resumes with a recent state after reconnecting. The USB Serial Monitor provides local evidence that samples and LED decisions continued. Broker loss alone demonstrates loss of MQTT. For a Wi-Fi outage, interrupt the ESP32’s dedicated access point while keeping USB power on.

## Checkpoint and marking

The checkpoint and report together are worth **3%**. The individual quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Demonstrate the LED’s measured effect, both switching directions, retention in the band, and local control with Wi-Fi unavailable. | 1.5% |
| Report and code | Include wiring, calibration table, threshold justification, Node-RED trace, and timestamped local evidence during the outage. Submit firmware and flow JSON. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Which measurement shows that the LED is part of a physical feedback loop? | With ambient light fixed, changing the LED output changes the LDR reading used by the controller. |
| 2. The reading is exactly equal to the upper threshold and the LED is ON. What happens? | It stays ON. OFF requires a reading strictly above the upper threshold. |
| 3. Why could the LED oscillate in a steady room despite using hysteresis? | The LED’s optical step or measurement variation may span the band, causing successive reversals. |
| 4. Node-RED stops receiving data during Wi-Fi loss. What evidence shows that the controller still operates? | A USB Serial trace and physical observation of the LED switching as light changes while Wi-Fi is down. |

## References

- [Espressif — Arduino ESP32 ADC API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html)
- [Espressif — ESP32 ADC pin guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html#adc)
- [FreeRTOS — xQueueOverwrite](https://html.freertos.org/Documentation/02-Kernel/04-API-references/06-Queues/11-xQueueOverwrite)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
