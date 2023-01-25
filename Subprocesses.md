# Example BPMN model
We use the following two BPMN models to describe the Formalization of BPMN Subprocesses (either embedded or referenced in call activities).

![BPMN process with a subprocess (including a start event)](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess.svg)

The model above is a normal subprocess including _start event_, while the model below does not have a _start event_.
If there is no start event in the subprocess, all activities and gateways (except Event-based gateways) **without** incoming sequence flows will receive a token when the subprocess starts.

![BPMN process with a subprocess (without a start event)](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess-no-start-event.svg)

# Example GT rules

# Rule Generation Template

![Rule Generation Template for Subprocesses with a start event.](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/subprocess_template.svg)

# Example GT rules in Groove