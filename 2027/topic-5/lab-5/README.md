# SYS-301 | Lab 5
## MQTT Control of a Physical LED

**Estimated time:** 120 minutes.  
**Requirements:** A classic ESP32 DevKit, external LED, 220–330 Ω resistor, USB cable, breadboard, Node-RED, a local Mosquitto broker, and the Lab 4 phyphox flow. Install ESP32 board support and the **PubSubClient** Arduino library before uploading the sketch.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Send ON and OFF commands from Node-RED to a physical LED through MQTT. Verify each command using the ESP32’s state publication and direct observation. Then use motion from phyphox to turn the LED on and a quiet-period timer to turn it off.

```mermaid
flowchart LR
    A["phyphox phone"] -->|"HTTP snapshots"| B["Node-RED"]
    B -->|"Command"| C["MQTT broker"]
    C -->|"Command"| D["ESP32"]
    D --> E["Physical LED"]
    D -->|"Reported state"| C
    C -->|"Reported state"| B
```

## A. Wire the LED and set the MQTT topics

1. Disconnect USB power before wiring. Connect **GPIO23 → resistor → LED anode** and **LED cathode → GND**. On most through-hole LEDs, the longer lead is the anode. Use the documented pinout for your board if it does not expose GPIO23, then update the pin in the sketch.
2. Use the broker address, port, and credentials provided by your instructor. If the broker runs on your lab computer, the ESP32 needs that computer’s LAN address. Use a local network that allows the ESP32 and Node-RED to reach the broker.
3. Replace `team01` with your assigned identifier in the sketch and in both Node-RED MQTT nodes.

| Direction | Team 01 topic | Payload |
|---|---|---|
| Node-RED → ESP32 | `sys301/team01/led/cmd` | `ON` or `OFF` |
| ESP32 → Node-RED | `sys301/team01/led/state` | `ON` or `OFF` |

## B. Upload the ESP32 sketch

Enter your Wi-Fi and MQTT settings. Set a unique MQTT client ID for your ESP32. If your instructor supplies a broker without login credentials, leave `MQTT_USERNAME` empty. Open the Serial Monitor at **115200 baud** after upload.

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <cstring>

const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* MQTT_HOST = "YOUR_BROKER_LAN_IP";
constexpr uint16_t MQTT_PORT = 1883;
const char* MQTT_USERNAME = "YOUR_MQTT_USERNAME";
const char* MQTT_PASSWORD = "YOUR_MQTT_PASSWORD";

const char* MQTT_CLIENT_ID = "sys301-team01-led";
const char* CMD_TOPIC = "sys301/team01/led/cmd";
const char* STATE_TOPIC = "sys301/team01/led/state";

constexpr uint8_t LED_PIN = 23;
constexpr unsigned long MQTT_RETRY_MS = 3000;

WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);
bool ledOn = false;
unsigned long lastMqttAttempt = 0;

void publishState() {
    const char* state = ledOn ? "ON" : "OFF";
    if (mqtt.publish(STATE_TOPIC, state, false)) {
        Serial.print("Reported state: ");
        Serial.println(state);
    } else {
        Serial.println("Could not publish LED state");
    }
}

void onCommand(char* topic, byte* payload, unsigned int length) {
    if (std::strcmp(topic, CMD_TOPIC) != 0) {
        return;
    }

    if (length == 2 && std::memcmp(payload, "ON", 2) == 0) {
        ledOn = true;
    } else if (length == 3 && std::memcmp(payload, "OFF", 3) == 0) {
        ledOn = false;
    } else {
        Serial.println("Ignored command: expected ON or OFF");
        return;
    }

    digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
    publishState();
}

void setup() {
    pinMode(LED_PIN, OUTPUT);
    digitalWrite(LED_PIN, LOW);
    Serial.begin(115200);

    WiFi.mode(WIFI_STA);
    WiFi.setAutoReconnect(true);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

    mqtt.setServer(MQTT_HOST, MQTT_PORT);
    mqtt.setCallback(onCommand);
    lastMqttAttempt = millis() - MQTT_RETRY_MS;
}

void loop() {
    if (WiFi.status() != WL_CONNECTED) {
        delay(20);
        return;
    }

    if (!mqtt.connected()) {
        const unsigned long now = millis();
        if (now - lastMqttAttempt < MQTT_RETRY_MS) {
            delay(20);
            return;
        }
        lastMqttAttempt = now;

        const bool connected = MQTT_USERNAME[0] == '\0'
            ? mqtt.connect(MQTT_CLIENT_ID)
            : mqtt.connect(MQTT_CLIENT_ID, MQTT_USERNAME, MQTT_PASSWORD);

        if (!connected) {
            Serial.print("MQTT connection failed. State: ");
            Serial.println(mqtt.state());
            return;
        }

        if (!mqtt.subscribe(CMD_TOPIC, 0)) {
            Serial.println("Could not subscribe to command topic");
            mqtt.disconnect();
            return;
        }

        Serial.println("MQTT connected and listening for LED commands");
        publishState();
    }

    mqtt.loop();
}
```

The callback uses the received length when checking the command bytes. It applies valid commands to the pin before publishing the state. Each accepted command produces a state report, even if it requests the current state. [PubSubClient API](https://pubsubclient.knolleary.net/api.html) · [Espressif Wi-Fi API](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/wifi.html)

## C. Test manual MQTT commands in Node-RED

1. Create a tab named **SYS-301 Lab 05**. Add two Inject nodes named **Manual ON** and **Manual OFF**, with string payloads `ON` and `OFF`.
2. Wire both to **MQTT Out**. Use your broker endpoint and credentials. Set the topic to `sys301/team01/led/cmd` with your team identifier. Use QoS **0** and set **Retain** to **false**.
3. Add **MQTT In → Debug**. Use the same broker configuration, subscribe to the team's `led/state` topic at QoS **0**, and display `msg.payload`. If needed, configure MQTT In to return the payload as text.
4. Deploy and wait for the MQTT nodes and the ESP32 to connect. Click **Manual ON**, then **Manual OFF**. For each, record the command, the state received in Debug, and what you see at the LED. Keep the phone-triggered path disconnected during this test.

## D. Add motion-triggered ON and timed OFF

1. Add a Function node named **Detect motion**. It expects the processed Lab 4 message containing `magnitude_mps2`. Paste the code below.

```javascript
const magnitude = msg.payload?.magnitude_mps2;
const threshold = 1.5; // m/s² away from stationary magnitude

if (!Number.isFinite(magnitude) || Math.abs(magnitude - 9.81) <= threshold) {
    return null;
}

return msg;
```

2. Connect the Function output to **both** branches below. Connect both branch outputs to the existing MQTT Out node. For testing, you may also connect both branch outputs to a Debug node named **Motion commands** to timestamp each command.

| Branch | Configuration |
|---|---|
| Immediate ON | Change node **Motion ON** sets `msg.payload` to the string `ON`. |
| Quiet-period OFF | Trigger node **Quiet timeout** sends nothing initially, waits **3 seconds**, then sends the string `OFF`. Enable **extend delay if new message arrives**. Use one timer for the stream and leave repeating output disabled. |

3. Test the automatic command path before connecting live data. Add a temporary Inject node with payload type **JSON** and value `{"magnitude_mps2":12.0}`. Wire it to **Detect motion**, deploy, and trigger once. The LED should turn on and then turn off about three seconds later. Try sending a second event before those three seconds elapse and observe how it moves the OFF time.
4. Connect the validated measurement output from your Lab 4 Function node to **Detect motion**. If Lab 4 and Lab 5 are on separate tabs, use a **Link Out** in Lab 4 and a connected **Link In** in Lab 5. Keep the temporary Inject available for repeatable tests, then use live phone readings for the checkpoint.
5. Activate Lab 4 polling. Move the phone gently back and forth to create a detectable deviation, then hold it still. During this test, leave the manual ON/OFF buttons idle. The quiet timer starts from the most recent **detected** motion event, so the measured interval can differ from three seconds after the instant your hand stops.

## E. Verify and record results

| Test | Expected command or behavior | Observed MQTT state | Observed LED | Evidence or timing |
|---|---|---|---|---|
| Manual ON | `ON` | | | |
| Manual OFF | `OFF` | | | |
| Simulated motion input | `ON`, then `OFF` after about 3 s | | | |
| Live phone motion | `ON` after a detected event | | | |
| Live quiet period | `OFF` about 3 s after the last detected event | | | |

A repeated motion event can generate another ON command while the LED stays on. Use the last ON on the **Motion commands** branch when testing the interval to OFF. The ESP32's state report reflects the firmware output. The physical LED is verified by observation.

## Troubleshooting

| Symptom | What to check |
|---|---|
| The ESP32 does not connect to the broker. | Verify Wi-Fi access, broker LAN address and port, credentials, and that each team has a unique client ID. |
| Node-RED shows connected but the LED does not respond. | Check that the ESP32 subscribed to the same command topic and that the payloads are uppercase strings. |
| Debug reports ON but the LED is dark. | Verify GPIO selection, LED polarity, series resistor, and ground. |
| Manual commands work but live motion has no effect. | Verify the Lab 4 output reaches **Detect motion** and that `magnitude_mps2` is numeric. Test with the simulated input before adjusting the threshold. |
| The LED turns off during repeated detected events. | Verify delay extension is enabled and the same motion events reach both the ON and timeout branches. |

## Review questions

1. Which topic carries commands and which topic carries firmware-reported state?
2. Why do you verify the LED by observation after receiving its reported state?
3. If two motion events are detected one second apart, when should the OFF command be sent?
4. Why might slow phone rotation fail to trigger this rule?

## Checkpoint and submission

Demonstrate manual ON/OFF, then show a motion-triggered ON followed by a quiet-period OFF. Submit the completed test table, wiring and Node-RED screenshots, a Debug trace, your ESP32 sketch, and review answers. Export `SYS301_Lab05_<student-id>.json`. If live integration uses Link nodes between tabs, include the relevant Lab 4 nodes and links in your export as well. Replace Wi-Fi and MQTT passwords with placeholders in the files you submit.

## References

- [Node-RED Cookbook — MQTT](https://cookbook.nodered.org/mqtt/)
- [Node-RED Cookbook — Trigger a flow when a message is missing](https://cookbook.nodered.org/basic/trigger-timeout)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
