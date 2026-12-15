# SYS-301 | Lab 11
## Simple TinyML — Motion Classification on ESP32

**Estimated time:** 120 minutes after installation.  
**Requirements:** Smartphone with phyphox, Node-RED, a reachable Mosquitto broker, ESP32 DevKit and USB cable, Arduino IDE with ESP32 board support and **PubSubClient**, and Python 3 with **NumPy**. Extract the accompanying **SYS-301 Lab 11 starter ZIP** before beginning.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Collect labeled accelerometer windows for **stationary**, **slow tilt**, and **shake**. Train and evaluate a 4–8–3 neural network on a computer, then run the trained model on the ESP32 using live Node-RED feature vectors.

```mermaid
flowchart LR
    A["phyphox acceleration"] -->|"HTTP sample batches"| B["Node-RED windows and features"]
    B -->|"Labeled CSV"| C["Python training and evaluation"]
    C -->|"Generated model header"| D["ESP32 inference"]
    B -->|"Live vector over MQTT"| D
    D -->|"Class and timing over MQTT"| E["Node-RED Debug"]
```

## A. Configure acquisition and feature extraction

1. Open **Acceleration with g** in phyphox, enable **Remote Access**, and start the experiment. Verify that the phone's address opens from the Node-RED computer. Use a trusted local lab network that allows direct communication.
2. Create a tab named **SYS-301 Lab 11**. Wire **Inject → Build batch request → HTTP Request → Motion windows and features**. Set Inject to repeat every **0.5 seconds**. Paste the contents of `make_request.js` and `motion_windows.js` into the two Function nodes respectively. In **Build batch request**, replace the example `phone` value with the exact address displayed by phyphox.
3. Configure HTTP Request to use **GET** and return **a parsed JSON object**. Leave the HTTP Request node URL field blank so that it uses `msg.url`. Set **Motion windows and features** to **3 outputs**. The request first reads the latest timestamp and then requests newer values, using `acc_time` as the reference for all three axes. [phyphox remote interface](https://phyphox.org/docs/remote-interface/) · [Node-RED Cookbook — Parsed HTTP JSON](https://cookbook.nodered.org/http/parse-json-response)
4. Wire output 3 to Debug and display `msg.payload`. Deploy with the phone recording and check that windows appear. A new window supplies `window_id`, sample count, start/end times, and the four features. Add a manual **Reset phone cursor** Inject node with Boolean `msg.reset = true`, wired directly to **Build batch request**. Use it if you clear or switch the phyphox experiment, then wait for new window evidence.

| Feature index | CSV name | Definition | Units |
|---:|---|---|---|
| 0 | `std_mag` | Population standard deviation of the acceleration vector magnitude | m/s² |
| 1 | `rms_step` | RMS of the Euclidean changes between consecutive acceleration vectors | m/s² |
| 2 | `angle_deg` | Angle between the mean vectors at the beginning and end of the window, using the first and last 10% of samples | Degrees |
| 3 | `std_z` | Population standard deviation of the phone’s z-axis readings | m/s² |

The extractor uses non-overlapping two-second windows, requires at least 20 samples, and restarts a window after a gap longer than 0.20 s. A fast poll rate alone does not guarantee a complete window; check the evidence timerange and sample count.

## B. Record three sessions and build the dataset

1. Create a **new** writable file named `motion_features.csv` on the Node-RED host. Write this header and end it with a newline:

```csv
session,label,std_mag,rms_step,angle_deg,std_z
```

2. Connect output 2 of **Motion windows and features** to a **write file** node. Enter the complete file path, set **append to file**, and enable **Add newline**. Each CSV row represents one completed labeled window.
3. Add an Inject node named **Set capture label** with a JSON payload such as `{"session":"train_a","label":"stationary"}`. Wire it to a Change node that sets the **flow** property `motionCapture` to the message property `payload`. Leave that Change node's output unwired. Add a second Inject node named **Stop labeled capture** with JSON payload `{}` wired to the same Change node.
4. Record three separate sessions called `train_a`, `train_b`, and `test_c`. In each session record **stationary**, **slow_tilt**, and **shake** in separate segments. Enter each session/label pair in the Inject node, deploy the edited node if needed, and trigger it before collecting that segment. Start each action before triggering the label, and keep it up for approximately **25–30 seconds**. Aim for at least **10 accepted windows per class per session**. Click **Stop labeled capture** before repositioning the phone or changing class. The extractor clears its partial window and skips the first batch when the capture label or session changes.
5. Between sessions, put the phone down, then restart the collection routine. Record any differences in the grip, orientation, or movement. Keep `test_c` reserved for the final evaluation.

| Label | How to collect each segment |
|---|---|
| `stationary` | Keep the phone still on a desk or hold it steadily. |
| `slow_tilt` | Repeat gentle orientation changes, spending time moving gradually between orientations. |
| `shake` | Hold the phone securely and move it back and forth quickly enough to differ from slow tilt. |

## C. Train and evaluate

On the training computer, change into the extracted starter directory. Install **NumPy** if needed (`python -m pip install numpy`). Copy the CSV into this directory or use its absolute path. Run:

```bash
python train_motion.py motion_features.csv --train train_a train_b --test test_c
```

The script fits the mean and scale of each feature on the training sessions, trains a 4–8–3 network with one ReLU hidden layer, and prints the confusion matrix for the held-out session. The rows are **actual** classes and the columns are **predicted** classes, in order **stationary**, **slow_tilt**, **shake**. It writes `MotionClassifier/motion_model.h` next to the Arduino sketch. Use the generated header from your own data. Keep class order and feature order unchanged.

| Actual / Predicted | stationary | slow_tilt | shake |
|---|---:|---:|---:|
| stationary | [ ] | [ ] | [ ] |
| slow_tilt | [ ] | [ ] | [ ] |
| shake | [ ] | [ ] | [ ] |

Record the held-out accuracy and explain one observed confusion or limitation of the test. A single phone and user can produce a useful lab result even though they do not establish performance across phones or users.

## D. Deploy and trace live inference

1. Open `MotionClassifier/MotionClassifier.ino` in Arduino IDE after generating its header. Enter the Wi-Fi and MQTT details. Replace `team01` in the topics and configure a unique client identifier. Upload and check the Serial Monitor at **115200 baud**.
2. Wire **Motion windows and features** output 1 to an **MQTT Out** node on `sys301/team01/motion/features`. Use QoS 0 and leave retain disabled. The payload is a five-field CSV string in the format:

   `window_id,std_mag,rms_step,angle_deg,std_z`

3. Wire an **MQTT In** node on `sys301/team01/motion/result` to a Debug node. Configure parsed JSON output. Deploy and click **Stop labeled capture**. This returns the extractor to live mode. Feature output 1 is used in live mode; labeled examples go to CSV output 2 instead.
4. Repeat the movements. Find a feature vector on output 3 and the matching ESP32 result using `window_id`. Across several windows, record the output labels and measured `inference_us`. The duration measures calculation on the ESP32 and excludes windowing and data transport.

| Movement tested | Window ID | Predicted class | ESP32 inference (µs) | Observation |
|---|---:|---|---:|---|
| Stationary | [ ] | [ ] | [ ] | [ ] |
| Slow tilt | [ ] | [ ] | [ ] | [ ] |
| Shake | [ ] | [ ] | [ ] | [ ] |

## Troubleshooting

| Symptom | What to check |
|---|---|
| GET requests fail | Check Remote Access, the phone address, the local network, and that HTTP Request uses `msg.url`. |
| Timestamp moves backwards or no new samples arrive after a restart | Start the experiment and click **Reset phone cursor**. Allow new data to accumulate before judging output. |
| Polls work but no complete windows appear | Confirm the correct experiment and timestamp-referenced queries. Inspect gaps and check that the device provides enough samples per window. |
| Training cannot find all labels | Check the exact session names and labels, the CSV header, the append path, and the per-class window counts. |
| Arduino cannot find `motion_model.h` | Run the trainer and save the generated header in the same `MotionClassifier` directory as the sketch. |
| ESP32 sends no live result | Stop labeled capture, verify aligned command topics and QoS, and match Debug’s window ID to the returned JSON. |

## Checkpoint and submission

Demonstrate a live feature vector and ESP32 prediction with the same window ID for at least two motions. Submit session counts, a labeled CSV excerpt, the held-out confusion matrix and accuracy, a matched input/result trace, ESP32 inference time, and a brief explanation of one failure case. Include your generated header, Arduino sketch, and exported Node-RED flow `SYS301_Lab11_<student-id>.json`. Replace credentials with placeholders.

## References

- [phyphox — Remote interface](https://phyphox.org/docs/remote-interface/)
- [Node-RED — Multiple Function outputs and message context](https://nodered.org/docs/user-guide/writing-functions)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
