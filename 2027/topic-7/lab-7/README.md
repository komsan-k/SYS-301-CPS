# SYS-301 | Lab 7
## Physical Feedback and Hysteresis

**Estimated time:** 120 minutes.  
**Requirements:** Classic ESP32 DevKit with GPIO23 and GPIO34 exposed, LED, 220–330 Ω resistor, LDR, 10 kΩ resistor, breadboard, USB cable, controllable ambient light, Arduino IDE with ESP32 board support and PubSubClient, local Mosquitto broker, and Node-RED. FlowFuse Dashboard 2.0 from Lab 6 is used to plot measurements.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Build a local feedback loop in which the ESP32 uses the LDR reading to control the LED. Select two thresholds based on physical measurements, test the state between thresholds, and use USB Serial to confirm that the controller still works when Wi-Fi is unavailable.

```mermaid
flowchart LR
    A["Ambient light"] --> B["Light at LDR"]
    B --> C["ESP32 ADC and controller"]
    C --> D["Physical LED"]
    D --> B
    C --> E["MQTT and Node-RED"]
```

## A. Wire and position the components

Disconnect USB power before wiring. Use the following connections on a classic ESP32 DevKit. For another board, consult its pinout and change both the wiring and firmware pin constants. Use an ADC1 input when Wi-Fi runs on the classic ESP32. [Espressif — ESP32 ADC pin guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html#adc)

| Component | Wiring |
|---|---|
| LED | GPIO23 → 220–330 Ω resistor → LED anode. LED cathode → GND. |
| LDR divider | ESP32 **3.3 V** → LDR → junction → **10 kΩ** resistor → GND. Connect the junction to **GPIO34**. |
| Physical placement | Aim part of the LED light at the LDR. Keep the LED-to-LDR path open as you change ambient light with an external lamp or a card. |

The LDR resistance normally falls as illumination increases. With the LDR on the 3.3 V side of this divider, the junction voltage and ADC reading increase with light. Use raw ADC counts throughout the lab. The 12-bit setting gives a nominal count range of 0 to 4095. A count is not a calibrated lux value. [Espressif — Arduino ESP32 ADC API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html)

## B. Upload the firmware and measure the feedback effect

Enter your Wi-Fi and broker settings and replace `team01` with your assigned identifier in the client ID and both topics. The example assumes MQTT port 1883. Leave the username empty only if your lab broker is configured for anonymous connections. Start with `CALIBRATION_MODE = true`. In the Serial Monitor at **115200 baud**, send **0** or **1** to force the LED OFF or ON. The fixed switching thresholds are used when calibration mode is false.

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include <freertos/FreeRTOS.h>
#include <freertos/queue.h>
#include <freertos/task.h>
#include <cstdio>

constexpr uint8_t LED_PIN = 23;
constexpr uint8_t LDR_PIN = 34;
constexpr uint16_t LOWER_ADC = 1200;  // Replace after calibration.
constexpr uint16_t UPPER_ADC = 1900;  // Replace after calibration.
constexpr bool CALIBRATION_MODE = true;
constexpr unsigned long CONTROL_MS = 100;
constexpr unsigned long TELEMETRY_MS = 500;
constexpr unsigned long MQTT_RETRY_MS = 3000;

static_assert(LOWER_ADC < UPPER_ADC && UPPER_ADC <= 4095,
              "Choose ordered thresholds within the 12-bit ADC range.");

const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* MQTT_HOST = "YOUR_BROKER_LAN_IP";
constexpr uint16_t MQTT_PORT = 1883;
const char* MQTT_USER = "YOUR_MQTT_USERNAME";
const char* MQTT_PASSWORD = "YOUR_MQTT_PASSWORD";
const char* CLIENT_ID = "sys301-team01-light";
const char* TELEMETRY_TOPIC = "sys301/team01/light/telemetry";
const char* STATE_TOPIC = "sys301/team01/led/state";

struct Snapshot {
    unsigned long uptimeMs;
    uint16_t adc;
    bool ledOn;
};

QueueHandle_t latestSnapshot = nullptr;
bool ledOn = false;

uint16_t readLight() {
    uint32_t sum = 0;
    constexpr unsigned int samples = 8;
    for (unsigned int i = 0; i < samples; ++i) {
        sum += analogRead(LDR_PIN);
    }
    return static_cast<uint16_t>(sum / samples);
}

bool nextLedState(uint16_t adc, bool previous) {
    if (adc < LOWER_ADC) {
        return true;
    }
    if (adc > UPPER_ADC) {
        return false;
    }
    return previous;
}

void telemetryTask(void*) {
    WiFiClient wifiClient;
    PubSubClient mqtt(wifiClient);
    WiFi.mode(WIFI_STA);
    WiFi.setAutoReconnect(true);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    mqtt.setServer(MQTT_HOST, MQTT_PORT);

    unsigned long lastAttempt = millis() - MQTT_RETRY_MS;
    unsigned long lastPublish = millis() - TELEMETRY_MS;
    int reportedLed = -1;

    for (;;) {
        if (WiFi.status() == WL_CONNECTED) {
            const unsigned long now = millis();
            if (!mqtt.connected() && now - lastAttempt >= MQTT_RETRY_MS) {
                lastAttempt = now;
                const bool connected = MQTT_USER[0] == '\0'
                    ? mqtt.connect(CLIENT_ID)
                    : mqtt.connect(CLIENT_ID, MQTT_USER, MQTT_PASSWORD);
                if (connected) {
                    reportedLed = -1;
                }
            }

            if (mqtt.connected()) {
                mqtt.loop();
                Snapshot sample;
                if (now - lastPublish >= TELEMETRY_MS &&
                    xQueuePeek(latestSnapshot, &sample, 0) == pdPASS) {
                    lastPublish = now;
                    const char* state = sample.ledOn ? "ON" : "OFF";
                    char payload[144];
                    const int length = snprintf(
                        payload, sizeof(payload),
                        "{\"uptime_ms\":%lu,\"adc\":%u,\"low\":%u,"
                        "\"high\":%u,\"led\":\"%s\",\"calibration\":%s}",
                        sample.uptimeMs, static_cast<unsigned>(sample.adc),
                        static_cast<unsigned>(LOWER_ADC),
                        static_cast<unsigned>(UPPER_ADC), state,
                        CALIBRATION_MODE ? "true" : "false"
                    );
                    if (length > 0 && length < static_cast<int>(sizeof(payload))) {
                        mqtt.publish(TELEMETRY_TOPIC, payload, false);
                    }
                    const int currentLed = sample.ledOn ? 1 : 0;
                    if (currentLed != reportedLed &&
                        mqtt.publish(STATE_TOPIC, state, false)) {
                        reportedLed = currentLed;
                    }
                }
            }
        }
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}

void setup() {
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);
    digitalWrite(LED_PIN, LOW);
    analogReadResolution(12);

    latestSnapshot = xQueueCreate(1, sizeof(Snapshot));
    if (latestSnapshot == nullptr ||
        xTaskCreate(telemetryTask, "telemetry", 6144, nullptr, 1, nullptr) != pdPASS) {
        Serial.println("Telemetry unavailable; local control will continue.");
    }
    Serial.println("uptime_ms,adc,low,high,led,wifi");
}

void loop() {
    const uint16_t adc = readLight();

    if (CALIBRATION_MODE) {
        while (Serial.available() > 0) {
            const int command = Serial.read();
            if (command == '0' || command == '1') {
                ledOn = command == '1';
            }
        }
    } else {
        ledOn = nextLedState(adc, ledOn);
    }

    digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
    const Snapshot sample{millis(), adc, ledOn};
    if (latestSnapshot != nullptr) {
        xQueueOverwrite(latestSnapshot, &sample);
    }
    Serial.printf("%lu,%u,%u,%u,%s,%s\n", sample.uptimeMs,
                  static_cast<unsigned>(adc), static_cast<unsigned>(LOWER_ADC),
                  static_cast<unsigned>(UPPER_ADC), ledOn ? "ON" : "OFF",
                  WiFi.status() == WL_CONNECTED ? "up" : "down");
    delay(CONTROL_MS);
}
```

The Arduino loop runs the LED controller roughly every 100 ms. A separate task publishes a recent snapshot roughly every 500 ms when connected. Its single-entry queue keeps current data and does not replay missed readings after an outage. Use USB Serial to see local readings even while Node-RED receives nothing. [FreeRTOS queue reference](https://html.freertos.org/Documentation/02-Kernel/04-API-references/06-Queues/11-xQueueOverwrite) · [PubSubClient API](https://pubsubclient.knolleary.net/api.html)

## C. Select and verify the thresholds

1. Hold ambient light steady at a dim level. Force the LED OFF, then ON, and record a stable range for both states. Repeat at a brighter level. Observe that changing the LED alone changes the reading. If you cannot see the change above the ordinary variation, adjust the LED-to-LDR distance or aim.
2. Choose ordered thresholds $L$ and $H$. Use the table below to check the expected response. In the dim condition with LED OFF, a reading below $L$ should start the LED. The resulting LED-ON reading should stay at or below $H$. In the bright condition with LED ON, a reading above $H$ should stop it. The resulting LED-OFF reading should stay at or above $L$. Allow room for noise, and check the size of the LED-induced step close to the switching levels.
3. Set `LOWER_ADC` and `UPPER_ADC` to your chosen counts, set `CALIBRATION_MODE = false`, and upload again. The LED begins OFF at boot.

| Ambient condition | ADC range, LED forced OFF | ADC range, LED forced ON | Observed LED-induced change |
|---|---|---|---|
| Dim | [ ] | [ ] | [ ] |
| Bright | [ ] | [ ] | [ ] |
| Near a switching level, if available | [ ] | [ ] | [ ] |

| Current ADC reading $x$ | Controller output |
|---|---|
| $x < L$ | ON |
| $L \le x \le H$ | Hold the previous state |
| $x > H$ | OFF |

To verify the hold behavior, first trigger ON under dim light and then bring the reading into the band without crossing $H$. Next trigger OFF with bright light and bring the reading into the band without crossing $L$. Compare the LED output in the two trials.

## D. Monitor the loop in Node-RED

1. Use an **MQTT In** node with QoS 0 and **a parsed JSON object** as the output type. Subscribe to your team's `sys301/team01/light/telemetry` topic. Wire it to Debug while checking the connection. During automatic operation a message should contain `adc`, `low`, `high`, `led` (`ON` or `OFF`), `uptime_ms`, and `calibration: false`.
2. Use one FlowFuse Dashboard `ui-chart` set to **Line**, **Timescale**, and **Append**. Keep the chart series set to `msg.topic` and use `msg.payload` for Y. Attach the Function node below to MQTT In, and wire its first output to the chart. Wire the second output to a `ui-text` widget labeled **Applied LED state**. The chart plots the three ADC-count values. The text widget displays the reported state. [FlowFuse Dashboard — Time-series charts](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)

```javascript
const data = msg.payload;
if (!data || ![data.adc, data.low, data.high].every(Number.isFinite) ||
    (data.led !== "ON" && data.led !== "OFF")) {
    return null;
}

const traces = [
    { topic: "Light (ADC)", payload: data.adc },
    { topic: "Lower threshold", payload: data.low },
    { topic: "Upper threshold", payload: data.high }
];
return [traces, { payload: data.led }];
```

3. In the Function configuration, set **Outputs** to **2**. Keep MQTT In → Debug attached so you can capture a timestamped state trace. The dashboard uses the Node-RED receipt time. The packet's `uptime_ms` comes from the ESP32 and is available for comparison with the local Serial log.

## E. Test local control and Wi-Fi loss

Use an instructor-approved dedicated access point or hotspot. Keep USB power and Serial Monitor connected, interrupt the ESP32’s Wi-Fi link, and verify that the Serial column `wifi` reads `down`. While disconnected, change the ambient light enough to cross both thresholds and observe the LED. Restore Wi-Fi and verify Node-RED receives fresh telemetry again. If you can interrupt only the broker, label that trial **MQTT outage** and use the Serial Wi-Fi column to distinguish it from a Wi-Fi outage.

| Check | Expected result | Actual result or evidence |
|---|---|---|
| Dim from OFF | Reading below $L$ produces ON. | [ ] |
| Bright from ON | Reading above $H$ produces OFF. | [ ] |
| Inside the band after ON and after OFF | Output holds the previous state in each run. | [ ] |
| Wi-Fi unavailable | Serial reports Wi-Fi down and the physical LED still responds to threshold crossings. | [ ] |
| Wi-Fi restored | Current telemetry reappears in Node-RED after reconnect. | [ ] |

### Troubleshooting

| Symptom | Check |
|---|---|
| More light gives lower counts. | Verify that the LDR goes to 3.3 V and the fixed resistor to GND. |
| LED has little or no effect on the LDR. | Aim the LED toward the LDR, adjust spacing, and repeat the forced ON/OFF measurement at fixed ambient light. |
| LED switches repeatedly under steady lighting. | Check whether the LED-induced change spans the band. Widen the band or reduce how much of the LED’s light reaches the LDR, then retest. |
| LED never switches in automatic mode. | Check that calibration mode is false and your test covers both thresholds. Inspect the measured ranges for saturation or insufficient ambient variation. |
| The controller runs locally but no chart points appear. | Check the broker address, matching telemetry topic, parsed JSON setting, and two-output Function wiring. |

## Review questions

1. What evidence shows that the LED affects the signal used to control it?
2. Why can the same ADC value between the thresholds produce ON in one trial and OFF in another?
3. How could the LED itself cause repeated switching even when ambient light is steady?
4. What did the Serial and Node-RED observations show during Wi-Fi loss?

## Checkpoint and submission

Demonstrate both switching directions, hold behavior, and local control during the outage. Submit the wiring diagram or photo, calibration table, threshold justification, a chart and timestamped state trace, Serial evidence from the outage, the ESP32 sketch, and the Node-RED export `SYS301_Lab07_<student-id>.json`. Replace saved network credentials with placeholders in submitted files.
