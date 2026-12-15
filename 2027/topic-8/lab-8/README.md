# SYS-301 | Lab 8
## Digital Twin I — Live State Synchronization

**Estimated time:** 120 minutes.  
**Requirements:** Lab 7 ESP32 LED–LDR circuit, Arduino IDE with ESP32 board support and PubSubClient, a reachable Mosquitto broker, Node-RED, and FlowFuse Dashboard 2.0.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Build a Node-RED representation of the lighting module with distinct entries for **requested LED state**, **ESP32-reported GPIO state**, and **LDR-measured light**. Record when each entry was last updated and show a stale label when either telemetry stream stops arriving.

```mermaid
flowchart LR
    A["Manual command"] --> B["MQTT broker"]
    A --> E["Node-RED twin"]
    B --> C["ESP32 and LED"]
    C --> D["LDR measurement"]
    C -->|"GPIO report"| B
    D -->|"Light telemetry via ESP32"| B
    B -->|"Two telemetry streams"| E
```

## A. Prepare the hardware and MQTT topics

Reuse the Lab 7 hardware. On a classic ESP32, the external LED uses **GPIO23** with a 220–330 Ω series resistor. The junction of the LDR and 10 kΩ resistor uses **GPIO34**. Wire the divider as **3.3 V → LDR → junction → 10 kΩ → GND**. Position the LDR so it receives some light from the LED. Keep the room lighting steady during command tests. [Espressif — ESP32 ADC guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html#adc)

| MQTT purpose | Team 01 topic | Payload |
|---|---|---|
| Node-RED command to ESP32 | `sys301/team01/led/cmd` | String `ON` or `OFF` |
| ESP32 firmware-reported GPIO state | `sys301/team01/led/state` | String `ON` or `OFF` |
| ESP32 LDR measurement | `sys301/team01/light/telemetry` | JSON object such as `{"adc":1470,"uptime_ms":8000}` |

Use QoS 0 and publish without retention. Replace `team01` with your assigned ID in the sketch and the Node-RED topics. Close or disable any other flow that sends commands to your team's LED during the trial.

## B. Upload the ESP32 firmware

This sketch receives manual ON/OFF commands, writes GPIO23, reports the applied output, and publishes periodic LDR readings. The state topic publishes after an accepted command and about once per second during normal operation. Periodic reports let the twin stay fresh while the LED state is unchanged.

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include <cstdio>
#include <cstring>

constexpr uint8_t LED_PIN = 23;
constexpr uint8_t LDR_PIN = 34;
constexpr unsigned long REPORT_MS = 1000;
constexpr unsigned long RETRY_MS = 3000;
constexpr uint16_t MQTT_PORT = 1883;

const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* MQTT_HOST = "YOUR_BROKER_LAN_IP";
const char* MQTT_USER = "YOUR_MQTT_USERNAME";
const char* MQTT_PASSWORD = "YOUR_MQTT_PASSWORD";
const char* CLIENT_ID = "sys301-team01-twin";
const char* CMD_TOPIC = "sys301/team01/led/cmd";
const char* STATE_TOPIC = "sys301/team01/led/state";
const char* LIGHT_TOPIC = "sys301/team01/light/telemetry";

WiFiClient transport;
PubSubClient mqtt(transport);
bool appliedLed = false;
unsigned long lastAttempt = 0;
unsigned long lastReport = 0;

void reportState() {
    mqtt.publish(STATE_TOPIC, appliedLed ? "ON" : "OFF", false);
}

void reportLight() {
    uint32_t sum = 0;
    constexpr unsigned int samples = 8;
    for (unsigned int i = 0; i < samples; ++i) {
        sum += analogRead(LDR_PIN);
    }

    char payload[80];
    const int length = snprintf(payload, sizeof(payload),
        "{\"adc\":%u,\"uptime_ms\":%lu}",
        static_cast<unsigned>(sum / samples), millis());
    if (length > 0 && length < static_cast<int>(sizeof(payload))) {
        mqtt.publish(LIGHT_TOPIC, payload, false);
    }
}

void onCommand(char* topic, byte* payload, unsigned int length) {
    if (std::strcmp(topic, CMD_TOPIC) != 0) {
        return;
    }

    if (length == 2 && std::memcmp(payload, "ON", 2) == 0) {
        digitalWrite(LED_PIN, HIGH);
        appliedLed = true;
    } else if (length == 3 && std::memcmp(payload, "OFF", 3) == 0) {
        digitalWrite(LED_PIN, LOW);
        appliedLed = false;
    } else {
        return;
    }
    reportState();
}

void setup() {
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);
    digitalWrite(LED_PIN, LOW);
    analogReadResolution(12);
    WiFi.mode(WIFI_STA);
    WiFi.setAutoReconnect(true);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    mqtt.setServer(MQTT_HOST, MQTT_PORT);
    mqtt.setCallback(onCommand);
    lastAttempt = millis() - RETRY_MS;
    lastReport = millis() - REPORT_MS;
}

void loop() {
    if (WiFi.status() != WL_CONNECTED) {
        delay(20);
        return;
    }

    const unsigned long now = millis();
    if (!mqtt.connected()) {
        if (now - lastAttempt < RETRY_MS) {
            delay(20);
            return;
        }
        lastAttempt = now;
        const bool connected = MQTT_USER[0] == '\0'
            ? mqtt.connect(CLIENT_ID)
            : mqtt.connect(CLIENT_ID, MQTT_USER, MQTT_PASSWORD);
        if (!connected) {
            Serial.print("MQTT connection state: ");
            Serial.println(mqtt.state());
            return;
        }
        if (!mqtt.subscribe(CMD_TOPIC, 0)) {
            mqtt.disconnect();
            return;
        }
        Serial.println("Connected to MQTT and listening for LED commands");
        lastReport = now - REPORT_MS;
    }

    if (mqtt.loop() && now - lastReport >= REPORT_MS) {
        lastReport = now;
        reportState();
        reportLight();
    }
    delay(20);
}
```

If your instructor supplies a broker that accepts anonymous connections, set `MQTT_USER` to an empty string. The firmware initializes the LED to OFF after a reset. The applied state report is the firmware's record of the GPIO command. Use the independent light measurement to observe its physical effect. [PubSubClient API](https://pubsubclient.knolleary.net/api.html)

## C. Build the synchronized state in Node-RED

Create a tab named **SYS-301 Lab 08**. Configure all MQTT nodes to use the same broker and matching team topics.

| Branch | Node configuration |
|---|---|
| Operator intent and command | Two manual Inject nodes send string `ON` or `OFF`. Wire both to **MQTT Out** on the command topic. Wire them in parallel through a **Change** node that sets `msg.event` to `request`, then to the twin Function. |
| GPIO state report | Use **MQTT In** on the state topic, with text output. Pass it through a **Change** node setting `msg.event` to `state`, then to the twin Function. |
| LDR measurement | Use **MQTT In** on the light topic, with parsed JSON output. Pass it through a **Change** node setting `msg.event` to `light`, then to the twin Function. |
| Freshness check | Use an **Inject** node repeating every **0.5 seconds**. Add a message property `msg.event` with the string `tick`, or set that property with a Change node. Wire it only to the twin Function. |

Create one Function node named **Update lighting twin** and set **Outputs** to **4**. Paste the code below. Each state value is paired with the Node-RED receipt or request time. The tick recalculates ages without changing the stored values or refreshing either telemetry timestamp.

```javascript
const STALE_MS = 3000;
const now = Date.now();
const twin = context.get("lightingTwin") || {
    requested: null,
    reported: null,
    light: null
};

switch (msg.event) {
    case "request":
        if (msg.payload !== "ON" && msg.payload !== "OFF") return null;
        twin.requested = { value: msg.payload, atMs: now };
        break;
    case "state":
        if (msg.retain === true ||
            (msg.payload !== "ON" && msg.payload !== "OFF")) return null;
        twin.reported = { value: msg.payload, atMs: now };
        break;
    case "light": {
        const reading = msg.payload;
        if (msg.retain === true || !reading ||
            !Number.isInteger(reading.adc) ||
            reading.adc < 0 || reading.adc > 4095) return null;
        twin.light = {
            value: reading.adc,
            atMs: now,
            deviceUptimeMs: reading.uptime_ms
        };
        break;
    }
    case "tick":
        break;
    default:
        return null;
}

if (msg.event !== "tick") context.set("lightingTwin", twin);

function view(entry, isTelemetry) {
    if (entry === null) {
        return { value: null, atUtc: null, ageMs: null, status: "unknown" };
    }

    const ageMs = Math.max(0, now - entry.atMs);
    return {
        value: entry.value,
        atUtc: new Date(entry.atMs).toISOString(),
        ageMs,
        status: !isTelemetry ? "last request" :
            (ageMs >= STALE_MS ? "stale" : "fresh")
    };
}

function display(entry, unit = "") {
    return entry.value === null
        ? "Unknown — no entry yet"
        : entry.value + unit + " | " + entry.status + " | " + entry.atUtc;
}

const requested = view(twin.requested, false);
const reported = view(twin.reported, true);
const light = view(twin.light, true);

return [
    { payload: display(requested) },
    { payload: display(reported) },
    { payload: display(light, " ADC counts") },
    {
        payload: {
            event: msg.event,
            evaluatedUtc: new Date(now).toISOString(),
            requested,
            reported,
            light,
            lightUptimeMs: twin.light === null ? null : twin.light.deviceUptimeMs
        }
    }
];
```

Create a FlowFuse dashboard page for **Lab 08** and wire Function outputs 1–3 to `ui-text` widgets named **Requested LED state**, **Applied GPIO state**, and **Measured light**. Set the widget value to `msg.payload`. Wire output 4 to a **Debug** node and select `msg.payload`. The Debug view contains the structured state; use it to read precise timestamps. When inspecting an event trace, focus on `request`, `state`, and `light` entries. The repeated `tick` entries show freshness checks. [Node-RED — Function context](https://nodered.org/docs/user-guide/writing-functions) · [FlowFuse Dashboard — Text widget](https://dashboard.flowfuse.com/nodes/widgets/ui-text.html)

## D. Track one command and test a dropout

1. Deploy. Verify that periodic GPIO and light entries become **fresh** while the requested state remains unknown until the first command.
2. Send OFF and allow the light reading to settle. Then send one ON request. Record the request time, the time Node-RED receives the next matching GPIO report, and the LDR reading before and after the switch. Compare the LED state by direct observation. Send OFF again and check the light response. Avoid sending other commands during these observations.
3. Stop ESP32 telemetry without stopping Node-RED, for example by disconnecting the ESP32 from its dedicated Wi-Fi link. Wait at least four seconds. Verify that the last report and light reading remain visible and are marked stale. Note whether the MQTT broker is still reachable from the computer.
4. Restore the device link. Check that each field returns to fresh when its next valid message arrives. If you power-cycled the ESP32 instead, record that it rebooted, initialized the LED to OFF, and restarted its device uptime. The last request displayed by Node-RED may now differ from the reported GPIO state.

| Check | Expected behavior | Observed state, reading, and time |
|---|---|---|
| First valid telemetry | GPIO and light become fresh independently. | [ ] |
| Manual ON | Requested ON appears; GPIO reports ON; measured light changes at the next observed response. | [ ] |
| Manual OFF | Requested OFF appears; GPIO reports OFF; light responds under the same ambient conditions. | [ ] |
| Loss of ESP32 telemetry | Each last-known telemetry value is marked stale after three seconds, evaluated on the next tick. | [ ] |
| Recovery | Fresh reports and measurements replace stale indications. | [ ] |

## Review questions

1. Which message updates each of the three displayed values?
2. Why can requested ON appear while the GPIO field still shows OFF?
3. If the light field is stale but the GPIO field is fresh, what data are still arriving?
4. After an ESP32 restart, why can the last requested state differ from the first reported GPIO state?

## Checkpoint and submission

Demonstrate the command, state report, measured response, and disconnect/reconnect behavior. Submit a dashboard screenshot, timestamped Debug trace, completed observations, review answers, the ESP32 sketch, and the Node-RED export `SYS301_Lab08_<student-id>.json`. Replace saved network credentials with placeholders in submitted files.
