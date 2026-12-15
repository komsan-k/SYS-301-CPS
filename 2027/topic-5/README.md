# SYS-301 | Teaching Guide
## Lab 5 — MQTT Control of a Physical LED

**Audience:** Students who have built the Node-RED decision, timeout, and phyphox flows in Labs 2–4.  
**Duration:** 120 minutes.  
**Resources:** Node-RED, a reachable Mosquitto broker, a classic ESP32 DevKit, external LED, 220–330 Ω resistor, breadboard, USB cable, smartphone with phyphox, Arduino IDE with ESP32 board support, and the PubSubClient library.

## Learning objectives

By the end of the session, students can:

1. Identify the MQTT publisher, subscriber, broker, topics, and payloads for a physical control system.
2. Send ON and OFF commands from Node-RED and verify the ESP32’s reported GPIO state against direct observation of the LED.
3. Convert the acceleration magnitude from Lab 4 into an event and use a retriggerable timeout to switch the LED off.
4. Distinguish a broker connection, a published command, a device-reported state, and physical evidence.

## Preparation

- Provide a broker address reachable by both the ESP32 and Node-RED. If Mosquitto runs on the same computer as Node-RED, use that computer’s LAN address in the ESP32 sketch. Give each group its broker credentials and a unique team identifier. Students must use matching MQTT topic names in their firmware and flow. Use a trusted local lab network. [Eclipse Mosquitto configuration reference](https://mosquitto.org/man/mosquitto-conf-5.html)
- Confirm that the board exposes **GPIO23**. The manuscript uses an active-high external LED on that pin. For an ESP32 variant with a different pinout, select an available output and update the sketch and wiring together.
- Keep a working Lab 4 flow ready. Test the manual command path before enabling phone polling. Prepare a simulated motion snapshot for cases where a phone connection is delayed.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–15 min | Draw the two MQTT paths. Introduce separate command and state topics. | Identify the publisher and subscriber for each topic. |
| 15–35 min | Demonstrate the LED circuit and ESP32 sketch. | Wire the LED, enter network and team settings, and upload the code. |
| 35–60 min | Build the Node-RED command and state flows. | Test manual ON and OFF and compare the reported state with the physical LED. |
| 60–85 min | Reuse the Lab 2 decision pattern and Lab 3 Trigger pattern with live Lab 4 data. | Simulate a motion event, then connect the phone and test the quiet-period timeout. |
| 85–110 min | Run practical checkpoints and review test evidence. | Demonstrate manual control and automatic return to OFF; export the flow. |
| 110–120 min | Administer the individual quiz. | Explain topic separation, acknowledgments, and timer behavior. |

## Teaching notes

### Two paths through one broker

| Purpose | Publisher | Subscriber | Team 01 topic | Payload |
|---|---|---|---|---|
| Request an action | Node-RED | ESP32 | `sys301/team01/led/cmd` | Exact string `ON` or `OFF` |
| Report applied GPIO state | ESP32 | Node-RED | `sys301/team01/led/state` | Exact string `ON` or `OFF` |

Publish both messages without retention in this lab. The ESP32 switches the GPIO before publishing the applied state. A Debug message on the state topic is evidence from the firmware. A direct observation of the LED is separate evidence about the physical output. A loose wire or reversed LED can leave the firmware reporting ON while the LED stays dark. The broker connection indicator alone only describes the client’s broker connection.

The starter uses QoS 0 so students can focus on the end-to-end path. Keep the broker and both clients connected during the normal tests. The sketch initializes the output to OFF at boot and republishes its current state when it connects. Node-RED may miss that initial publication if its subscriber comes online later. A subsequent manual command produces a fresh report. [PubSubClient API](https://pubsubclient.knolleary.net/api.html)

### From phone motion to a timed action

Use `magnitude_mps2` from Lab 4. Start with the rule `abs(magnitude_mps2 - 9.81) > 1.5`. Explain that it detects a deviation from the stationary magnitude and can miss a slow change in orientation or a short event between polls.

Fan accepted motion events out to two branches. One sends ON immediately. The Trigger sends nothing initially and sends OFF three seconds after the **last detected motion event**, with delay extension enabled. This design can send more than one ON during a motion burst. An ON command sets a state, so a repeated ON leaves the LED on.

| Time | Example event | Expected command |
|---:|---|---|
| 0.0 s | First detected motion | ON immediately |
| 1.0 s | Another detected motion | ON again; restart the quiet timer |
| 4.0 s | Three seconds since the last detected motion | OFF |

Demonstrate with a single injected Lab 4-style message before using live phone measurements. During the integrated test, keep manual controls idle so students can attribute each command to the correct source. The phone triggers the action. The LED’s physical light level is not measured in this lab.

## Checkpoint and marking

The practical checkpoint and report together are worth **3%**. The individual quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Manual ON/OFF works, firmware state matches the observed LED, and motion turns the LED on before the quiet timer turns it off. | 1.5% |
| Report and flow export | Wiring evidence, exported Node-RED flow, firmware, and a test trace connecting command, device-reported state, and physical observation. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Which component publishes on the command topic and which subscribes? | Node-RED publishes and the ESP32 subscribes. The broker routes the message. |
| 2. Node-RED receives ON on the state topic, but the LED is dark. What has been verified and what should you inspect? | The ESP32 reports that it applied ON. Inspect the physical LED circuit, including pin selection, polarity, ground, and wiring. |
| 3. Detected motion events arrive at 0 s and 1 s. When should the three-second quiet timer issue OFF? | Around 4 s, three seconds after the most recent detected event. |
| 4. Why can slow rotation of a phone miss the motion rule? | Rotation can change the axis components while leaving their magnitude close to 9.81 m/s². |

## References

- [Node-RED Cookbook — MQTT](https://cookbook.nodered.org/mqtt/)
- [Node-RED Cookbook — Trigger a flow when a message is missing](https://cookbook.nodered.org/basic/trigger-timeout)
- [Espressif — Arduino ESP32 Wi-Fi API](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/wifi.html)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
