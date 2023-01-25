# Example BPMN model
We use the following BPMN model to describe the Formalization of **parallel gateways**.

![BPMN process with a parallel gateway followed by two tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/parallel-gateway.svg)

# Example GT rules

![Parallel Gateway Rule forking the sequence flow](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/pg_fork_rule.svg)

The rule above implements the _parallel gateway p1_, while the rule below implements the _parallel gateway p2_.
The rules only show the parts of the BPMN process model affected by the rule application. All other parts of the given BPMN process model are not shown for better presentation.

![Parallel Gateway Rule synching the sequence flow](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/pg_synch_rule.svg)

Furthermore, the rules only match tokens with certain positions, not the structure of the given BPMN process model (as seen in the Groove rules below). This keeps the graphs as small as possible during rewriting, leading to faster rule matching.

# Rule Generation Template

![Parallel Gateway Rule Generation Template](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/pg_template.svg)

A _parallel gateway_ can synchronize and fork the control flow simultaneously.
Thus, one rule is generated that deletes one token from each incoming sequence flow and adds one to each outgoing sequence flow.

# Example GT rules in Groove

![Groove Rule for parallel gateway p1](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/p1.png)

![Groove Rule for parallel gateway p2](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/p2.png)

The example rules above implement the parallel gateways p1 and p2 in Groove. The first rule implements p1 and forks the control flow by creating two tokens, while the second synchronizes the control flow, implementing p2.