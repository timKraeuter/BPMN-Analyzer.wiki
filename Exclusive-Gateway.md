# Example BPMN model
We use the following BPMN model to describe the Formalization of BPMN activities.

![BPMN process with an exclusive gateway followed by two tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/exclusive-gateway.svg)

# Example GT rules

![Exclusive Gateway Rule to Activity A](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_A_rule.svg)

![Exclusive Gateway Rule to Activity B](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_B_rule.svg)

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].

![Rule Generation Template for exclusive gateways](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/exg_template.svg)

Exclusive Gateways are triggered by exactly one incoming sequence flow, and exactly one outgoing sequence flow is triggered. Thus, one rule must be generated for every combination of incoming and outgoing sequence flows.
However, the resulting rule is simple since it only deletes a token from an incoming sequence flow and adds a token to an outgoing sequence flow.

# Example GT rules in Groove

![First Groove Rule for exclusive gateway e1](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_A.png)

![Second Groove Rule for exclusive gateway e1](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/e1_B.png)

The example rules above implement the exclusive gateway e1 in Groove. The first rule implements the decision to follow the sequence flow to Activity A after e1, while the second leads to the execution of Activity B.