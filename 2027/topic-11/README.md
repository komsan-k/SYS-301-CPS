# SYS-301 | Teaching Guide
## Lab 11 — Simple TinyML: Motion Classification on ESP32

**Audience:** Students who have used phyphox, Node-RED, MQTT, and the ESP32 in earlier SYS-301 labs.  
**Duration:** 120 minutes, with software installation before class.  
**Resources:** Smartphone with phyphox, ESP32 DevKit, USB cable, Node-RED, Mosquitto, Python 3 with NumPy, Arduino IDE with ESP32 board support and PubSubClient, the student manuscript, and the Lab 11 starter ZIP.

## Learning objectives

By the end of the session, students can:

1. Build non-overlapping windows from timestamped smartphone acceleration samples.
2. Explain four features that describe variation, sample-to-sample movement, and orientation change.
3. Train a small 4–8–3 neural network and evaluate it on a separately recorded session.
4. Export learned parameters and input scaling for inference on the ESP32.
5. Trace a live feature vector and its classification using a shared window ID.

## Preparation

- Check the phone’s **Acceleration with g** Remote Access endpoint from the Node-RED host. The supplied Node-RED Functions use batch queries referenced to `acc_time`. Groups that still have Lab 4 running can stop its polling while using the new batch flow.
- Ensure the coursework machine can import NumPy and that the Arduino IDE can build a basic Wi-Fi sketch. Give teams a broker address and unique MQTT topic and client identifiers.
- Verify the CSV output file path is writable by Node-RED. For teams waiting on network access, let them inspect captured data from a classmate or an instructor recording. Keep that provenance in their report.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–15 min | Introduce the sensing-to-inference path and define the three class actions. | Identify which device samples, computes features, trains, and performs inference. |
| 15–35 min | Demonstrate a batch request, a two-second window, and live feature output. | Verify that each complete window produces four features and a window ID. |
| 35–60 min | Explain session design, then supervise labeled recordings. | Record all three classes in each of two training sessions and one held-out session. |
| 60–80 min | Demonstrate training, feature scaling, and header export. | Run training and read the held-out confusion matrix. |
| 80–105 min | Walk through the ESP32 sketch and MQTT result path. | Upload the model, try all three movements, and capture matched input/result evidence. |
| 105–120 min | Run checkpoints and administer the quiz. | Explain one error and distinguish inference time from end-to-end delay. |

## Teaching notes

### Use windows rather than HTTP snapshots

Lab 4 displayed the newest sample from each poll. Lab 11 fetches new samples in batches, using the timestamp buffer to align the three axes. The same extractor processes both labeled and live windows. Each two-second window is non-overlapping. The starter drops incomplete or gapped windows, and drops a batch when the capture label or session changes so a partial transition does not become training data.

| Feature | What it contributes |
|---|---|
| Standard deviation of acceleration magnitude | Indicates how much the overall acceleration level varies. |
| RMS vector change between consecutive samples | Captures fast changes in the acceleration vector. It depends on sample cadence. |
| Angle between average start and end acceleration vectors | Tracks net orientation change under relatively slow motion. |
| Standard deviation of z-axis acceleration | Captures variation of an individual phone-fixed component. |

A slow tilt can keep the acceleration magnitude near gravity while the direction changes. Ask students why one magnitude feature alone can therefore confuse stationary and slow tilt. Have students use similar hold and cadence conventions across recording sessions; variations in orientation and motion are useful to document as part of the test.

### Distinguish training, testing, and deployment

| Stage | Where it runs | Output |
|---|---|---|
| Batch acquisition and feature extraction | Node-RED | A labeled feature row or a live four-feature vector |
| Model fitting | Computer running Python and NumPy | Training means/scales and learned weights/biases |
| Held-out evaluation | Computer, using the separate test-session rows | Confusion matrix and accuracy |
| Inference | ESP32 | Class label and inference duration |

The network has four inputs, eight ReLU hidden units, and three output logits for **stationary**, **slow tilt**, and **shake**. It has 67 learned weights and biases. Training uses a softmax loss. ESP32 inference uses the class with the highest logit. Feature means and scales are fitted on training-session windows and exported with the model. The device’s reported `inference_us` covers standardization and the network calculation. It excludes window collection, HTTP, and MQTT delays.

### Evaluate by session

Record all three classes in each of two training sessions and one held-out session. Put the phone down and restart the collection routine between sessions. Explain that using the same recording on both sides of a split can make a classifier appear better than it is on a new recording. Do not revisit the held-out session to tune model settings; reserve another recording if a new test is needed. Report how the material was collected, even when all sessions come from the same student and phone. A held-out session from the same phone tests a new recording under that setup.

## Checkpoint and marking

The checkpoint and report together are worth **3%**. The separate quiz is worth **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Show a live Node-RED feature vector and the ESP32 result with the same window ID. Demonstrate at least two class actions. | 1.5% |
| Report and code | Provide session counts, confusion matrix, one error analysis, a matched input/result trace, and the measured inference duration. Submit the flow, dataset excerpt, and generated header. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the final grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Why does Lab 11 request batches instead of only the latest acceleration value? | A window needs multiple aligned samples, including samples captured between polls, to describe changes over time. |
| 2. Which feature helps distinguish a slow tilt from a stationary phone when both have a magnitude near gravity? | The direction change between the start and end acceleration averages. |
| 3. Why use a separate recording session for the confusion matrix? | It tests the classifier on new data and avoids evaluating closely related windows from the training sessions. |
| 4. What does `inference_us` measure? | ESP32-side input standardization and network forward calculation time, excluding window formation and network communication. |

## References

- [phyphox — Remote interface and timestamp-referenced buffers](https://phyphox.org/docs/remote-interface/)
- [Node-RED — Writing Functions and context](https://nodered.org/docs/user-guide/writing-functions)
- [PubSubClient API](https://pubsubclient.knolleary.net/api.html)
