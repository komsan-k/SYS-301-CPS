# SYS-301 | Lab 2
## Sensor-Based Decisions in Node-RED

**Estimated time:** 90 minutes.  
**Requirements:** A computer with Node-RED running and a browser. The Lab 1 flow is a starting point. You can also create the input nodes from the instructions below.  
**Assessment:** Live checkpoint and report **3%** combined, plus an individual quiz **2%**.

## Objective

Build and test a Node-RED flow that converts simulated light measurements into LED commands. Use a Switch node to route each numeric reading and a Change node on each branch to produce the command. Debug displays the command that a physical actuator could later receive.

## Decision rule

The sensor values are simulated light levels in arbitrary units. Larger values represent brighter conditions.

| Simulated light level | Requested LED command |
|---|---|
| Below 40 | `ON` |
| At or above 40 | `OFF` |

```mermaid
flowchart TD
    A["Inject numeric light reading"] --> B["Change add topic"]
    B --> C{"Switch light threshold"}
    C -->|"Below 40"| D["Change command to ON"]
    C -->|"40 or higher"| E["Change command to OFF"]
    D --> F["Debug complete message"]
    E --> F
```

## Procedure

### A. Prepare the simulated readings

1. Open the Node-RED editor. Create a tab named **SYS-301 Lab 02**.
2. Create four Inject nodes named **Light 25**, **Light 39**, **Light 40**, and **Light 65**. On each node, set `msg.payload` to the matching **number**. Use manual triggering.
3. Wire all four Inject nodes to one Change node named **Label light reading**. Set `msg.topic` to the **string** `sys301/light`. You can copy the topic-labeling node from Lab 1.

### B. Configure the threshold

1. Add a Switch node named **Light threshold**. Set the property to `msg.payload`.
2. Add the rules in the order shown. In both rules, select the **number** type for 40.

| Output | Operator | Value | Connect to |
|---|---|---:|---|
| 1 (upper) | `<` | 40 | Command ON |
| 2 (lower) | `>=` (or `≥` in the editor) | 40 | Command OFF |

3. Select **check all rules**. The two rules are mutually exclusive for the numeric readings in this lab, so each test should produce one command.
4. Connect **Label light reading** to the Switch input.

### C. Form the commands and retain the input

1. Place two Change nodes named **Command ON** and **Command OFF**. Connect the Switch outputs as shown above.
2. In each Change node, add the following **Set** rules in order. For the first rule, select the `msg.` value type and enter `payload` to copy the message field. For the second rule, select **string** and enter the command without quotation marks.

| Order | Target property | Value in Command ON | Value in Command OFF |
|---|---|---|---|
| 1 | `msg.light` | Copy `msg.payload` | Copy `msg.payload` |
| 2 | `msg.payload` | `ON` | `OFF` |

3. Connect both Change nodes to one Debug node called **Decision result**. Set Debug to **complete msg object** and select **Deploy**.
4. Open the Debug sidebar and click **Light 39**. Expand the message. It should contain these fields, along with any additional metadata added by Node-RED.

```json
{
  "payload": "ON",
  "topic": "sys301/light",
  "light": 39
}
```

### D. Verify the result

Clear the Debug sidebar, trigger each input once, and complete the table. Each reading should generate exactly one message. Compare the stored numeric reading and the command string in that message.

| Input | Expected branch | Expected command | Observed `msg.light` | Observed `msg.payload` | Pass or fail |
|---:|---|---|---|---|---|
| 25 | Output 1 | `ON` | | | |
| 39 | Output 1 | `ON` | | | |
| 40 | Output 2 | `OFF` | | | |
| 65 | Output 2 | `OFF` | | | |

At the checkpoint, demonstrate 39 and 40 live and explain why they take different branches. Show that the command and the original reading are both visible.

## Troubleshooting

| Symptom | What to check |
|---|---|
| The commands are reversed. | Match Switch output 1 to Command ON and output 2 to Command OFF. |
| No command appears for 40. | Verify that rule 2 uses `>=` and both thresholds are numbers. Deploy after saving the edits. |
| A single reading produces two commands. | Check whether both comparisons include equality and whether an output has an extra wire. |
| The preserved reading displays `ON` or `OFF`. | Move the rule that copies `msg.payload` to `msg.light` above the rule that sets the command. |
| Debug only shows the command. | Select **complete msg object**, deploy, and expand a new entry. |

## Review questions

1. Which node chooses the branch, and which node changes the payload into a command?
2. Why does a reading of exactly 40 produce OFF? What would happen if the two rules were `< 40` and `> 40`?
3. Why does the flow save `msg.light` before it writes the command to `msg.payload`?
4. What command sequence would the readings 39, 40, 39, and 40 produce? What might that sequence look like on a physical LED?

## Submission

Submit a short report with the objective, a screenshot of the wired flow, the completed verification table, a Debug screenshot of the 39 and 40 results, and your answers to the review questions. With the Lab 02 tab active, export **current flow** via **Menu → Export**. Submit the JSON as `SYS301_Lab02_<student-id>.json`.

## References

- [Node-RED — Core nodes](https://nodered.org/docs/user-guide/nodes)
- [Node-RED — Working with messages](https://nodered.org/docs/user-guide/messages)
- [Node-RED — Importing and exporting flows](https://nodered.org/docs/user-guide/editor/workspace/import-export)
