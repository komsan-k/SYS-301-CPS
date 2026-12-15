# SYS-301 — Lab 11 Report
## Simple TinyML — Motion Classification on ESP32

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section and team | [Section and MQTT team identifier] |
| Date | [Date completed] |

Replace the bracketed prompts with your own results. Identify the recording sessions explicitly so the reader can verify that the training and test data were separate.

## 1. Objective and system setup

[Describe how your system acquires acceleration, builds features, trains the classifier, and runs inference on the ESP32.]

| Item | Configuration used |
|---|---|
| phyphox experiment and polling interval | [ ] |
| Window duration, minimum sample count, and allowed gap | [ ] |
| ESP32 board and MQTT input/output topics | [ ] |
| Model architecture | [Input, hidden, and output layer sizes.] |

[Insert a Node-RED flow screenshot or a labeled diagram from the phone to the classifier result.]

*Figure 1. [Identify where features are computed, where training runs, and where live inference runs.]*

## 2. Dataset and feature extraction

| Session ID | Role | `stationary` windows | `slow_tilt` windows | `shake` windows | Recording notes |
|---|---|---:|---:|---:|---|
| [e.g., train_a] | Training | [ ] | [ ] | [ ] | [Phone position, grip, or action.] |
| [e.g., train_b] | Training | [ ] | [ ] | [ ] | [What changed between sessions?] |
| [e.g., test_c] | Held-out test | [ ] | [ ] | [ ] | [How was this recording kept separate?] |

[Paste a short labeled CSV excerpt containing real feature rows.]

```csv
session,label,std_mag,rms_step,angle_deg,std_z
[Paste excerpt here.]
```

[Explain how you applied the same feature order during data collection and live inference. State which sessions supplied the feature means and scales.]

## 3. Training and held-out evaluation

| Training item | Recorded value |
|---|---|
| Training sessions and total accepted training windows | [ ] |
| Held-out session and accepted test windows | [ ] |
| Training settings | [Epochs and learning rate used.] |
| Generated weight and scaling header | [Filename or path.] |

**Confusion matrix** — Rows are actual labels and columns are predicted labels. Copy integer counts from the trainer.

| Actual / Predicted | `stationary` | `slow_tilt` | `shake` |
|---|---:|---:|---:|
| `stationary` | [ ] | [ ] | [ ] |
| `slow_tilt` | [ ] | [ ] | [ ] |
| `shake` | [ ] | [ ] | [ ] |

**Held-out accuracy** = [sum of diagonal counts] ÷ [sum of all counts] × 100 = **[ ]%**

[Explain one observed confusion between two classes. If there were no incorrect predictions, describe a limitation of the test, such as the number of users, phones, or sessions represented.]

## 4. Live ESP32 inference

For each trial, match the Node-RED input and the ESP32 result using the same `window_id`.

| Movement performed | Window ID | Predicted class | `inference_us` (µs) | Observation |
|---|---:|---|---:|---|
| Stationary | [ ] | [ ] | [ ] | [ ] |
| Slow tilt | [ ] | [ ] | [ ] | [ ] |
| Shake | [ ] | [ ] | [ ] | [ ] |

**Matched window evidence**

- **Node-RED** — [Paste one window ID and its feature vector in the order `std_mag, rms_step, angle_deg, std_z`.]
- **ESP32** — [Paste the result JSON with the same `window_id`, the `class`, and `inference_us`.]

[Explain what `inference_us` measures. Identify the other stages that contribute to the time from movement to the displayed classification.]

## 5. Discussion and conclusion

1. [Explain which feature helps distinguish a slow tilt from a stationary phone and why.]
2. [Explain why you tested on a separately recorded session.]
3. [Summarize your held-out result and whether the live examples behaved as expected. Describe one error or limitation and the evidence you used.]

## Submission checklist

- [ ] Demonstrated matching Node-RED and ESP32 window IDs for at least two motions.
- [ ] Included the session counts, labeled CSV excerpt, confusion matrix, accuracy calculation, and matched inference trace.
- [ ] Attached the generated `motion_model.h`, ESP32 sketch, and Node-RED export `SYS301_Lab11_<student-id>.json`.
- [ ] Replaced saved network credentials with placeholders.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
