# Example BPMN models
We use the following two BPMN models to describe the formalization of BPMN `subprocess`es (either embedded or referenced in call activities).

## Subprocess with a start event

![BPMN process with a subprocess (including a start event)](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess.svg)

The model above is a normal subprocess including _start event_, while the model below does not have a _start event_.

## Subprocess without a start event

![BPMN process with a subprocess (without a start event)](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess-no-start-event.svg)

If there is no start event in the subprocess, all activities and gateways (except Event-based gateways) **without** incoming sequence flows will receive a token when the subprocess starts.

# Example GT rules

## Subprocess with a start event

![Rule to start a subprocess with a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess_rule.svg)


The rule above starts the _Subprocess A_, while the rule below deletes the terminated _Subprocess A_.
Subprocess termination is implemented using a generic rule (see [[Process Termination|Process Termination]]).
The rules only show the parts of the BPMN process model affected by the rule application.
All other parts of the given BPMN process model are not shown for better presentation.

![Rule to delete a terminated subprocess](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess_rule_end.svg)

## Subprocess without a start event

![Rule to start a subprocess without a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess_rule_no_start_event.svg)

The rule above starts the _Subprocess B_. Since the subprocess does not have start events, a token will be added to each Activity and parallel or exclusive Gateway **without** incoming sequence flows.

# Rule Generation Template

## Subprocess with a start event

![Rule Generation Template for Subprocesses with a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess_template.svg)

Subprocess execution is similar to activity execution.
The upper template generates one rule for each incoming sequence flow.
The rule deletes an incoming token and adds a process snapshot representing a subprocess with a token at each start event.
The bottom rule template generates one rule to delete a terminated process snapshot and adds tokens at each outgoing sequence flow.
A generic rule terminates subprocesses (see [[Process Termination|Process Termination]]) if they neither have tokens nor subprocesses.

## Subprocess without a start event

![Rule Generation Template for Subprocesses without a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess_template_no_start_event.svg)

The rule generation without start events is similar, except that we add a token to every activity and gateway without incoming sequence flows instead of start events.
The rule to delete a terminated process snapshot is also generated but remains unchanged.

# Example GT rules in Groove

## Subprocess with a start event

![Groove Rule to start a subprocess with a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/start_subprocess.png)

Above, you can see the Groove rule to start the subprocess.
Below, you can see the Groove rule to delete the terminated subprocess.

![Groove Rule to delete a terminated subprocess](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/end_subprocess.png)

## Subprocess without a start event

![Groove Rule to start a subprocess without a start event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/start_subprocess_no_start_event.png)

Above, you can see the Groove rule to start the subprocess without a start event.
Activity A and the gateways e1 and p1 get tokens since they do not have incoming sequence flows.
The gateway behavior also changes to deleting tokens sitting at the gateway, not at the incoming sequence flows, as shown in [[Exclusive Gateway|Exclusive Gateway]] and [[Parallel Gateway|Parallel Gateway]].
The rule to end the subprocess does not change.