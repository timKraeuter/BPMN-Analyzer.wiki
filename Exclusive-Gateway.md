# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `exclusive gateway`s.

![BPMN process with an exclusive gateway followed by two tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/exclusive-gateway.svg)

# Example GT rules

![Exclusive Gateway Rule to Activity A](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_A_rule.svg)

The rule above implements the decision to follow the sequence flow to _Activity A_, while the rule below leads to the execution of _Activity B_.
Together the conflicting rules implement the behavior of the _exclusive gateway e1_.
The rules only show the parts of the BPMN process model affected by the rule application. All other parts of the given BPMN process model are not shown for better presentation.

![Exclusive Gateway Rule to Activity B](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_B_rule.svg)

Furthermore, the rules only match tokens with certain positions, not the structure of the given BPMN process model (as seen in the Groove rules below). This keeps the graphs as small as possible during rewriting, leading to faster rule matching.

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].

![Rule Generation Template for exclusive gateways](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/exg_template.svg)

Exclusive Gateways are triggered by exactly one incoming sequence flow, and exactly one outgoing sequence flow is triggered. Thus, one rule must be generated for every combination of incoming and outgoing sequence flows.
However, the resulting rule is simple since it only deletes a token from an incoming sequence flow and adds a token to an outgoing sequence flow.

# Example GT rules in Groove

![First Groove Rule for exclusive gateway e1](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_A.png)

![Second Groove Rule for exclusive gateway e1](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_B.png)

The example rules above implement the _exclusive gateway e1_ in Groove.
The first rule implements the decision to follow the sequence flow to _Activity A_ after e1, while the second leads to the execution of _Activity B_.