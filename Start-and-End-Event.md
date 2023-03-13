# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `start` and `end event`s.

![BPMN Process with only a start and end event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/start-and-end-event.svg)

# Example GT rules

The rule below triggers the end event.
The rules only show the parts of the BPMN process model affected by the rule application.
All other parts of the given BPMN process model are not shown.

![Rule for an end event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/end_rule.svg)

# Rule Generation Template

Start events do not need GT rules since the start graph of the GT system will contain a token for each outgoing sequence flow of a none start event (see [ICGT paper](https://github.com/timKraeuter/ICGT-2023/blob/main/paper.pdf)). 

![Rule Generation Template for End Events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/end_template.svg)

End event rules delete tokens one by one for each incoming sequence flow.
However, they do not terminate processes.
A generic rule terminates processes (see [[Process Termination|Process Termination]]) if they neither have tokens nor subprocesses.

# Example GT rules in Groove

The Groove rule for the end event is shown below.

![Groove Rule for the end event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/end_rule.png)