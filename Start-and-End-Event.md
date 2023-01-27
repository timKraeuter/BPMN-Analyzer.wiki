# Example BPMN model
We use the following BPMN model to describe the Formalization of BPMN start and end events.

![BPMN Process with only a start and end event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/start-and-end-event.svg)

# Example GT rules

![Rule for a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/start_rule.svg)

The rule above triggers the start event.
The rule below triggers the end event.
The rules only show the parts of the BPMN process model affected by the rule application.
All other parts of the given BPMN process model are not shown.

![Rule for an end event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/end_rule.svg)

# Rule Generation Template

Tokens on start events are deleted by start event rules, while one token for each outgoing sequence flow is added.
If a start event has more than one outgoing sequence flow, it creates one token for each of them.
Initially, the tokens on the start events are given by the start graph of the graph transformation system.

![Rule Generation Template for Start and End Events](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/start_and_end_template.svg)

End event rules delete tokens one by one for each incoming sequence flow.
However, they do not terminate processes.
A generic rule terminates processes (see [[Process Termination|Process Termination]]) if they neither have tokens nor subprocesses.

# Example GT rules in Groove

![Groove Rule for the start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/start_rule.png)

Above, you can see the Groove rule for start event.
The Groove rule for the end event is shown below.

![Groove Rule for the end event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/end_rule.png)