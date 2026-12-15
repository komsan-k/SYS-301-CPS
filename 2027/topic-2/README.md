# SYS-301 | Teaching Guide
## Lab 2 — Sensor-Based Decisions in Node-RED

**Audience:** Students who have completed the first Node-RED flow.  
**Duration:** 90 minutes.  
**Setup:** Node-RED and a browser. Students may reuse their Inject nodes and topic-labeling Change node from Lab 1. This session uses simulated light readings and displays commands in Debug.

## Learning objectives

By the end of the session, students can:

1. Translate a lighting requirement into two complementary threshold rules.
2. Use a Switch node to route numeric messages and Change nodes to form actuator commands.
3. Preserve the original reading so a command can be traced to the measurement that caused it.
4. Verify both branches and test the exact threshold value.

## Lesson plan

| Time | Instructor activity | Student activity |
|---|---|---|
| 0–10 min | Review `msg.payload`, `msg.topic`, and numeric payloads from Lab 1. | Identify the reading and stream label in a Debug entry. |
| 10–25 min | Derive the lighting rule and test the boundary on paper. | Predict commands for 25, 39, 40, and 65. |
| 25–45 min | Demonstrate Switch routing, then add the two Change nodes and inspect the resulting messages. | Trace 39 and 40 through the flow. |
| 45–70 min | Guide students as they build and verify their own flows. | Run all four tests and record the outcome. |
| 70–82 min | Run the checkpoint and review report evidence. | Demonstrate the two boundary tests and export the current flow. |
| 82–90 min | Administer the individual quiz. | Explain routing, the boundary, and command traceability. |

## Teaching notes

### From measurement to command

Use a simulated light level in arbitrary units. A smaller number represents a darker condition. The requirement is to request the LED **ON below 40** and **OFF at or above 40**. This policy produces one decision for every numeric reading in the exercise. A reading of 39 exercises the rule just below the boundary. A reading of 40 verifies which rule owns equality.

| Responsibility | Node or field | What students should observe |
|---|---|---|
| Generate a test measurement | Inject | `msg.payload` starts as a number. |
| Label the data stream | Change — Label light reading | `msg.topic` is `sys301/light`. |
| Evaluate the threshold | Switch — Light threshold | The message travels through the output for its matching rule. |
| Preserve the reading and encode the command | Change — Command ON or Command OFF | The first rule copies `msg.payload` to `msg.light`. The second sets `msg.payload` to the command string. |
| Inspect the result | Debug — Decision result | The complete message shows the command, original reading, and topic. |

### Live demonstration

1. Add two numeric Inject inputs for 39 and 40. Wire them through the topic-labeling Change node to a Switch. Set the Switch property to `msg.payload` and add `< 40` followed by `>= 40`, with both thresholds entered as numbers. Use the **check all rules** option.
2. Temporarily attach a separate Debug node to each Switch output. Trigger both inputs to show which branch receives each message. At this stage the payload is still the numeric reading.
3. Replace the temporary Debug connections with the two command Change nodes feeding one Debug node. In each Change node, copy the reading to `msg.light` before replacing the payload. Set Debug to **complete msg object**.
4. Trigger 39 and 40 again. The results should show `light: 39` with `payload: "ON"` and `light: 40` with `payload: "OFF"`. Add the 25 and 65 tests to verify readings farther from the threshold.

### Discussion prompts

- If we use `< 40` and `> 40`, what happens to a reading of exactly 40? Neither rule matches.
- If we use `<= 40` and `>= 40` with **check all rules**, what happens at 40? Both outputs receive a message, so the branches can produce conflicting commands.
- Why copy the reading before writing the command? It lets a student trace the command back to its input. Reversing the order would copy the command into `msg.light`.
- What happens with the sequence 39, 40, 39, 40? This rule requests ON, OFF, ON, OFF. Use it to introduce the switching problem students will revisit when they implement hysteresis in Lab 7.

## Checkpoint and marking

The combined checkpoint and report carry **3%** of the course grade. The individual quiz carries **2%**.

| Component | Evidence | Final-grade weight |
|---|---|---:|
| Practical checkpoint | Demonstrate both branches using 39 and 40. Each complete message contains one expected command and the original numeric reading. | 1.5% |
| Report and flow export | Submit the exported Lab 2 tab, a flow screenshot, Debug evidence, the four-case test table, and a boundary explanation. | 1.5% |
| Individual quiz | Four questions, each worth 0.5% of the course grade. | 2.0% |
| **Total** | | **5.0%** |

## Quiz and answer key

| Question | Expected answer |
|---|---|
| 1. Which node evaluates `msg.payload` and routes the reading to the matching branch? | Switch. |
| 2. What command should a numeric reading of 40 produce under the lab rule? Why? | OFF. The reading satisfies `>= 40`. |
| 3. Both rules use strict inequalities, `< 40` and `> 40`. How many commands does a reading of 40 produce? | Zero. Neither rule matches. |
| 4. In the command Change node, why set `msg.light` before changing `msg.payload`? | The first operation copies the original reading. If it ran second, it would copy the command string. |

## References

- [Node-RED — Core nodes](https://nodered.org/docs/user-guide/nodes)
- [Node-RED — Working with messages](https://nodered.org/docs/user-guide/messages)
