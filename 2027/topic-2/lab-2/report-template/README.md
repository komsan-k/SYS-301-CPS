# SYS-301 — Lab 2 Report
## Sensor-Based Decisions in Node-RED

| Student information | Details |
|---|---|
| Name | [Full name] |
| Student ID | [Student ID] |
| Section | [Lab section] |
| Date | [Date completed] |

Replace the bracketed prompts with your own work. Record the actual Node-RED outputs and attach your exported flow JSON when you submit the report.

## 1. Objective

[In one or two sentences, explain what your flow did with the simulated light readings and what you tested at the threshold.]

## 2. Flow and decision rule

[Insert a screenshot of the Node-RED workspace showing the four Inject nodes, the topic-labeling Change node, the Switch, both command Change nodes, and Debug.]

*Figure 1. [Describe how the flow turns a simulated light reading into an LED command.]*

| Configuration item | Setting used |
|---|---|
| Inject nodes | [List the four inputs and their data type.] |
| Topic-labeling Change node | [Record the topic assigned to the readings.] |
| Switch output 1 | [Record the comparison, threshold, and destination node.] |
| Switch output 2 | [Record the comparison, threshold, and destination node.] |
| Command Change nodes | [Record the two Set rules in the order they run.] |
| Debug | [Record the output setting used to inspect the command and original reading.] |

## 3. Verification results

[Briefly describe how you deployed the flow, triggered each input once, and inspected each result. A test passes when it produces exactly one command with the expected value and preserves the original numeric reading.]

| Input | Expected Switch output | Expected command | Observed `msg.light` | Observed `msg.payload` | Output message count | Pass or fail |
|---:|---:|---|---|---|---:|---|
| 25 | 1 | `ON` | [ ] | [ ] | [ ] | [ ] |
| 39 | 1 | `ON` | [ ] | [ ] | [ ] | [ ] |
| 40 | 2 | `OFF` | [ ] | [ ] | [ ] | [ ] |
| 65 | 2 | `OFF` | [ ] | [ ] | [ ] | [ ] |

[Insert a Debug sidebar screenshot showing the expanded messages for 39 and 40. Make sure the preserved reading and command are readable in both entries.]

*Figure 2. [Summarize the observed outputs just below and exactly at the threshold.]*

## 4. Review questions

1. **Which node chooses the branch, and which node changes the payload into a command?**  
   [Your answer.]

2. **Why does a reading of exactly 40 produce OFF? What would happen if both comparisons were strict, using `< 40` and `> 40`?**  
   [Explain which rule applies at equality, using your result for 40.]

3. **Why does the flow save `msg.light` before writing the command into `msg.payload`?**  
   [Explain what each field contains after both operations.]

4. **What command sequence would the readings 39, 40, 39, and 40 produce? What might that look like on a physical LED?**  
   [List the commands in order and describe the expected LED behavior.]

## 5. Conclusion

[Summarize whether the four observed outputs matched the rule. If you corrected a wiring or configuration issue, describe the change and the result after retesting.]

## Submission checklist

- [ ] Demonstrated readings 39 and 40 during the live checkpoint.
- [ ] Included the flow screenshot, Debug screenshot, and completed four-case test table.
- [ ] Answered all four review questions.
- [ ] Attached the current-flow export named `SYS301_Lab02_<student-id>.json`.

The live checkpoint and report together are worth **3%** of the course grade. The separate lab quiz is worth **2%**.
