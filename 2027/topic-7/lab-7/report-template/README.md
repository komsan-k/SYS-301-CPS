# SYS-301 — Lab 7 Report
## Physical Feedback and Hysteresis

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your own work. Report light measurements in **raw ADC counts** and use observations from your circuit.

## 1. Objective

[Explain how the ESP32 uses the LDR to control the LED, what the two thresholds do, and what you verified during the network interruption.]

## 2. Wiring and physical feedback

| Item | Configuration used |
|---|---|
| ESP32 board | [Board model.] |
| LED output | [GPIO and series resistor.] |
| LDR divider | [ADC pin, resistor, supply voltage, and connections.] |
| LED and LDR placement | [Distance or relative position, and how you varied ambient light.] |
| Node-RED telemetry topic | [Team telemetry topic.] |

[Insert a labeled photograph or circuit diagram showing the LED, LDR divider, GPIO pins, and ground.]

*Figure 1. [Describe how light from the LED reaches the LDR.]*

## 3. Calibration and threshold choice

With ambient light held steady for each row, record stabilized ADC ranges with the LED forced OFF and ON. Estimate the change in count when the LED turns on.

| Ambient condition | ADC range, LED OFF | ADC range, LED ON | Estimated LED-induced change (counts) |
|---|---|---|---:|
| Dim | [ ] | [ ] | [ ] |
| Bright | [ ] | [ ] | [ ] |
| Near a switching level, if measured | [ ] | [ ] | [ ] |

| Threshold setting | Selected value |
|---|---:|
| Lower threshold, L | [ ] counts |
| Upper threshold, H | [ ] counts |
| Hysteresis width, H − L | [ ] counts |

[Justify the thresholds using your measured ranges. Compare the band width with the observed LED-induced change and reading variation. Explain how you checked whether a switch could immediately reverse itself.]

## 4. Hysteresis verification

Set the controller to automatic mode before these tests. Report the readings and actual output for each initial condition.

| Test | Expected LED behavior | Observed ADC count or range | Observed LED state |
|---|---|---|---|
| Dim the sensor while the LED is OFF | Switch ON below L. | [ ] | [ ] |
| Bring the reading into the band after switching ON | Stay ON. | [ ] | [ ] |
| Brighten the sensor while the LED is ON | Switch OFF above H. | [ ] | [ ] |
| Bring the reading into the band after switching OFF | Stay OFF. | [ ] | [ ] |

[Insert the Node-RED chart showing measured light and both thresholds. Add a short timestamped state trace or annotate the chart with the ON and OFF events.]

*Figure 2. [Identify a threshold crossing and a period when the LED held its previous state inside the band.]*

## 5. Network interruption test

**Interruption tested** — [Wi-Fi outage or MQTT outage.]

| Phase | ESP32 uptime or timestamp | Serial `wifi` field | Local ADC and physical LED observation | Node-RED telemetry |
|---|---|---|---|---|
| Before interruption | [ ] | [ ] | [ ] | [ ] |
| During interruption, reading below L | [ ] | [ ] | [ ] | [ ] |
| During interruption, reading above H | [ ] | [ ] | [ ] | [ ] |
| After reconnection | [ ] | [ ] | [ ] | [ ] |

[Insert or paste a USB Serial excerpt covering the interruption. Explain whether local threshold switching continued and when Node-RED resumed receiving recent data. If only the broker was interrupted, label the test as an MQTT outage.]

## 6. Review questions

1. **What evidence shows that the LED affects the signal used to control it?**  
   [Use your measurements at fixed ambient light.]
2. **Why can the same ADC value inside the band produce ON in one trial and OFF in another?**  
   [Refer to the starting state and your hold tests.]
3. **How could the LED itself cause repeated switching under steady ambient light?**  
   [Relate the LED’s effect on the LDR to the hysteresis band.]
4. **What did USB Serial and Node-RED each show during the network interruption?**  
   [Explain which evidence establishes whether local control continued.]

## 7. Conclusion

[Summarize whether both thresholds, the hold behavior, and local operation during the interruption matched your expectations. Note any changes you made to the thresholds or sensor placement after testing.]

## Submission checklist

- [ ] Demonstrated switching in both directions, holding in the band, and local control during the interruption.
- [ ] Included wiring evidence, calibration ranges, and threshold justification.
- [ ] Included the Node-RED chart, timestamped state trace, and USB Serial outage evidence.
- [ ] Attached the ESP32 sketch and Node-RED export named `SYS301_Lab07_<student-id>.json`.
- [ ] Replaced saved credentials with placeholders in submitted files.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
