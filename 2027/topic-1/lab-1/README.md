# SYS-301 | Lab 1
## First Node-RED Flow

**Estimated time:** 90 minutes.  
**Requirements:** A computer with Node-RED running and a web browser.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Build a Node-RED flow that receives two simulated light readings, labels them, and displays them in the Debug sidebar. By the end of the lab, you should be able to tell which node created the reading, which node added the topic, and how to inspect both fields.

## Background

A lighting CPS can use a sensor to measure light, software to process the measurement, and an LED to act on a decision. In this lab, you supply the readings manually using **Inject**. The readings 35 and 65 use arbitrary units. **Change** adds the data-stream label and **Debug** displays the result.

```mermaid
flowchart LR
    A["Inject 35"] --> C["Change topic"]
    B["Inject 65"] --> C
    C --> D["Debug message"]
```

| Field | What it contains in this lab | Type |
|---|---|---|
| `msg.payload` | Simulated reading of 35 or 65 | Number |
| `msg.topic` | Data-stream label `sys301/light` | String |

## Procedure

### A. Send your first message

1. Open the Node-RED editor at `http://localhost:1880` if it is running on your computer. If your class uses a shared server, use the address provided by your instructor.
2. Add a flow tab and name it **SYS-301 Lab 01**.
3. Drag an **Inject** node and a **Debug** node from the palette into the workspace.
4. Open Inject and name it **Light 35**. Set its `msg.payload` type to **number** and enter **35**. Leave the topic unset or blank at this stage. Leave automatic repetition disabled.
5. Wire the output of Inject to the input of Debug. Configure Debug to show `msg.payload` in the Debug sidebar.
6. Select **Deploy**. Open the Debug sidebar and click the button on the left of **Light 35**. Confirm that the sidebar shows **35** as a number.

### B. Add the stream label

1. Remove the direct Inject-to-Debug wire.
2. Add a **Change** node called **Label light reading**. Configure one **Set** rule. On the left, select the `msg.` scope and enter `topic`. On the right, select **string** and enter `sys301/light`.
3. Wire **Light 35 → Label light reading → Debug**. Keep Debug set to `msg.payload`. Deploy and trigger the reading again.
4. In Debug, change the output selection to **complete msg object**. Deploy, trigger **Light 35**, and expand the new Debug entry. Find `payload: 35` and `topic: "sys301/light"`. You may also see a generated `_msgid` field.

### C. Add the second reading and run the tests

1. Add a second Inject node named **Light 65**. Set `msg.payload` to the **number** 65, and wire it to the existing Change node.
2. Deploy. In the complete-message view, click **Light 35** and then **Light 65**. Record the observed values and take a screenshot that shows both expanded entries.
3. Temporarily set Debug to display only `msg.payload`, deploy, and trigger a reading. Record what is visible.
4. Restore **complete msg object**, deploy, and trigger both readings again before the practical checkpoint.

| Test | Expected result | Observed result |
|---|---|---|
| Light 35, complete message | Numeric `payload` is 35 and `topic` is `sys301/light`. | |
| Light 65, complete message | Numeric `payload` is 65 and `topic` is `sys301/light`. | |
| Light 35, payload only | Numeric value 35 is visible in the Debug entry. Expand a complete-message entry to inspect the topic field. | |

Example message fields after the Change node:

```json
{
  "payload": 35,
  "topic": "sys301/light"
}
```

### D. Demonstrate and export

1. At the checkpoint, trigger both inputs and point to the numeric value and the topic in each Debug entry. Explain where each field was set.
2. With **SYS-301 Lab 01** active, open **Menu → Export**. Select **current flow**, then download the JSON. Name the file `SYS301_Lab01_<student-id>.json`.
3. Submit the JSON and a short report containing the objective, a flow screenshot, the completed test table, the Debug screenshot, and your answers to the review questions.

## Troubleshooting

| Symptom | What to check |
|---|---|
| The editor does not open. | Confirm Node-RED is running or verify the lab server address. |
| No entry appears after clicking Inject. | Check the wiring, verify that Debug is enabled and outputs to the sidebar, then deploy. Check the sidebar filter if needed. |
| Debug shows a timestamp. | Change the Inject payload type from timestamp to number and enter 35 or 65. |
| Debug shows the reading as text. | Open Inject, select the number type, enter the value again, and deploy. |
| I can see the reading but cannot inspect the topic field. | Set Debug to **complete msg object**, deploy, and expand a new entry. Verify that the wire passes through Change and the rule sets `msg.topic`. |

## Review questions

1. Which node creates the numeric reading? Which node sets the topic?
2. What changes between the two complete messages, and what stays the same?
3. Why can the complete-message view reveal information that is absent from the payload-only view?
4. If an ESP32 later supplies the light reading, which part of your flow would it replace?

## References

- [Node-RED — Creating your first flow](https://nodered.org/docs/tutorials/first-flow)
- [Node-RED — Working with messages](https://nodered.org/docs/user-guide/messages)
- [Node-RED — Importing and exporting flows](https://nodered.org/docs/user-guide/editor/workspace/import-export)
