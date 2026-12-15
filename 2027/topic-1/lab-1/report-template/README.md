# SYS-301 — Lab 1 Report
## First Node-RED Flow

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section | [Lab section] |
| Date | [Date completed] |

Replace the bracketed prompts with your own work. Record what your flow actually produced and attach the exported flow JSON when you submit the report.

## 1. Objective

[In one or two sentences, explain what you built and what you verified using the two simulated light readings.]

## 2. Flow and configuration

[Insert a screenshot of your Node-RED workspace. Show both Inject nodes, the shared Change node, the Debug node, and the wires.]

*Figure 1. [Describe what the flow does.]*

| Node | Configuration used |
|---|---|
| Inject — Light 35 | [Payload value and type] |
| Inject — Light 65 | [Payload value and type] |
| Change — Label light reading | [Rule, target property, assigned value, and type] |
| Debug | [The two output settings tested] |

## 3. Tests and results

[Briefly describe how you deployed the flow, triggered each input, and inspected the results.]

| Test | Expected result | Actual observation | Pass or fail |
|---|---|---|---|
| Light 35 with complete-message output | Numeric payload `35` and topic `sys301/light` | [Record the payload, its type, and the topic.] | [ ] |
| Light 65 with complete-message output | Numeric payload `65` and topic `sys301/light` | [Record the payload, its type, and the topic.] | [ ] |
| Light 35 with payload-only output | Numeric payload `35` | [Describe what was visible in this view.] | [ ] |

[Insert a Debug sidebar screenshot showing the two expanded complete-message entries. Make sure the payload and topic are readable in both.]

*Figure 2. [Identify the two inputs and the fields shown.]*

## 4. Review questions

1. **Which node creates the numeric reading? Which node sets the topic?**  
   [Your answer.]

2. **What changes between the two complete messages, and what stays the same?**  
   [Compare the payload and topic in your test results.]

3. **How does the complete-message view differ from the payload-only view?**  
   [Use your observations to explain what each setting displays.]

4. **If an ESP32 later supplies the light reading, which part of your flow would it replace?**  
   [Identify the node or nodes and explain their role.]

## 5. Conclusion

[State whether both readings reached Debug with the expected topic. If a result differed from your expectation, describe what you changed and what happened when you retested.]

## Submission checklist

- [ ] Demonstrated both readings at the live checkpoint.
- [ ] Included the workspace screenshot and the expanded Debug screenshot.
- [ ] Completed the test table and answered all four review questions.
- [ ] Attached the current-flow export named `SYS301_Lab01_<student-id>.json`.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
