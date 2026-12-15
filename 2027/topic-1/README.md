# SYS-301 | Teaching Guide
## Lab 1 — First Node-RED Flow

**Audience:** Students new to Node-RED.  
**Duration:** 90 minutes, with up to 30 additional minutes for setup or troubleshooting.  
**Resources:** A computer with Node-RED running, a web browser, and the companion student lab manuscript. No physical sensor, MQTT broker, or ESP32 is required for this session.

## Learning objectives

By the end of the session, students can:

1. Locate the palette, workspace, Deploy button, and Debug sidebar.
2. Explain how a message travels through a wire from one node to another.
3. Configure Inject to create a numeric reading, Change to label it, and Debug to inspect it.
4. Distinguish `msg.payload` from `msg.topic`, and a numeric value from text.
5. Test and export a simple flow as JSON.

## Lesson plan

| Time | Teaching activity | Student task |
|---|---|---|
| 0–10 min | Introduce the CPS example and identify its physical and software components. | Trace the path from an LDR measurement to a future LED action. |
| 10–25 min | Explain nodes, wires, messages, and the difference between configuring a flow and deploying it. | Predict what each node will do with a reading of 35. |
| 25–40 min | Demonstrate Inject → Debug, then add Change between the two nodes. | Compare payload-only and complete-message views. |
| 40–65 min | Guide independent construction and testing with two readings. | Build, deploy, and record the outputs for 35 and 65. |
| 65–80 min | Run the practical checkpoint and review the evidence required for the report. | Demonstrate the flow and export the Lab 1 tab. |
| 80–90 min | Administer the quiz. | Answer four short questions independently. |

## Teaching notes

### 1. Place the flow in the CPS

Use automatic lighting as the example. A light-dependent resistor (LDR) can provide a measurement, software can decide what to do with it, and an LED can act on that decision. Today, Inject supplies a simulated measurement, Change identifies the data stream, and Debug shows the result. The values 35 and 65 are simulated light levels in arbitrary units. Lab 2 will use the numeric reading to make a threshold decision.

| Flow element | Role in this lab | CPS connection |
|---|---|---|
| Inject | Creates a message when manually triggered | Stands in for a sensor source |
| Change | Sets `msg.topic` to `sys301/light` | Identifies the reading as part of the light data stream |
| Debug | Shows received messages in the editor | Makes the software pipeline observable during testing |

### 2. Explain the message contract

A Node-RED message is a JavaScript object. In this exercise, `msg.payload` carries the actual reading and `msg.topic` labels the data stream. `msg` is the name used to refer to the whole object, so the properties inside the expanded Debug entry appear as `payload` and `topic`. The topic is a local message property in this flow. Later, an MQTT node can use a topic to route messages through a broker.

An example after the Change node, showing the two fields students should inspect:

```json
{
  "payload": 35,
  "topic": "sys301/light"
}
```

The full message may also display `_msgid`, a message identifier assigned by Node-RED. Ask students to compare the value `35` with the string `"35"`. They may look similar in a simple display, but they have different types, which matters for downstream numeric processing.

### 3. Demonstrate and ask students to predict

1. Set Inject to the **number** 35. Wire it directly to Debug and leave Debug on `msg.payload`. Deploy, open the Debug sidebar, and click Inject's trigger button.
2. Replace the direct wire with **Inject → Change → Debug**. Configure Change to set `msg.topic` to the **string** `sys301/light`. Deploy and trigger. Ask students why Debug still displays 35.
3. Set Debug to **complete msg object**, deploy, and trigger again. Expand the entry. Ask which field Change edited and how the revised display reveals it.
4. Add a second Inject node with the numeric value 65 and wire it to the same Change input. Trigger both readings. Ask which field changes between the messages and which stays the same.

## Checkpoint and marking

Lab 1 contributes **5%** to the SYS-301 final grade. The following marking breakdown applies within the course guide's **3% checkpoint and report** and **2% quiz** allocations.

| Component | Evidence | Final grade weight |
|---|---|---:|
| Live checkpoint | Both Inject nodes produce numeric readings and feed a shared Change and Debug path. The topic is correct in both complete messages. | 1.5% |
| Report and flow export | The report contains a screenshot, test results, and an explanation of the two Debug views. The JSON export includes the Lab 1 tab. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Which node creates a message when a student clicks its trigger button? | Inject. |
| 2. The message contains `payload: 65` and `topic: "sys301/light"`. Which field carries the reading, and which identifies the data stream? | `msg.payload` carries the reading. `msg.topic` identifies the stream. |
| 3. The complete message shows `topic`, but the payload-only view does not show it. Where should you change the configuration to see it again? | In Debug, select **complete msg object** and deploy. The display setting controls what is shown. |
| 4. Debug shows the reading as a string. What should you change so it can be used as a numeric reading in the next lab? | Change the Inject payload type to **number**, enter the value, and deploy. |

## References

- [Node-RED — Creating your first flow](https://nodered.org/docs/tutorials/first-flow)
- [Node-RED — Core nodes](https://nodered.org/docs/user-guide/nodes)
- [Node-RED — Working with messages](https://nodered.org/docs/user-guide/messages)
