# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `inclusive gateway`s.

![BPMN Process with inclusive gateways](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/inclusive_gateway.svg)

Our implementation only covers well-formed BPMN models with two corresponding inclusive gateways, as in the example model.
Other problematic situations lead to much more involved and slower-running implementations or other restrictions on the models (see [[1]](https://doi.org/10.1016/j.is.2021.101934)).

Generally, we agree with Camunda that inclusive gateways should be avoided when modeling BPMN models (see the explanation and better alternative [here](https://github.com/bpmn-io/bpmnlint/blob/master/docs/rules/no-inclusive-gateway.md)).

We extend the typegraph to implement inclusive gateways by adding the type decision as seen below:

![BPMN Process with inclusive gateways](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/typegraph_inclusive.png)

# Example GT rules


![BPMN rule to split an inclusive gateway variant A](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_a.svg)

![BPMN rule to split an inclusive gateway variant AB](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_ab.svg)

The two rules above show the inclusive gateway split behavior, while the two below show the corresponding merge behavior.
Another split/merge behavior is just creating/consuming a token before/after activity B, but it is not shown here.
There is always a corresponding merge gateway for a split gateway due to the well-formed requirement mentioned earlier.

The advantage of creating decision nodes is that we can locally decide the merge behavior by inspecting tokens and the given decision.
This is more performant than checking if a merge is allowed globally (see [[1]](https://doi.org/10.1016/j.is.2021.101934)).
We still advise against using inclusive gateways due to their complex nature.

![BPMN rule to merge an inclusive gateway variant A](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_a_merge.svg)

![BPMN rule to merge an inclusive gateway variant AB](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_ab_merge.svg)

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].

![BPMN Process with inclusive gateways](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/iG_rule_template.svg)

The rule generation templates show the split and merge semantics separately. Since all models are well-formed, an inclusive gateway cannot split and merge simultaneously.

An inclusive **split** gateway can add tokens to any combination of outgoing flows (see powerset of outgoing flows).
The decision of which sequence flows got tokens is recorded in the yellow decision object.

Similarly, the corresponding **merge** gateway must be able to consume tokens in any combination of incoming sequence flows if the right decision object is present.
Thus, each incoming sequence flow is traced back to the outgoing sequence flow of the inclusive split gateway. The function c implements this and only works due to well-formed process models.

The semantics is best understood by consulting the examples in the other sections.

# Example GT rules in Groove

The three following rules implement the three possible scenarios of token creation by the inclusive gateway.
The decision taken for a certain scenario is recorded in a new decision object such that it can be reused when merging.

![Groove rule to split an inclusive gateway variant A](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_a_groove.png)

![Groove rule to split an inclusive gateway variant AB](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_ab_groove.png)

The rule below shows the merge rule for the split rule shown directly above.
An equivalent split/merge rule exists for the B scenario, which consumes the corresponding decision.

![Groove rule to merge an inclusive gateway variant A](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_a_merge_groove.png)

![Groove rule to merge an inclusive gateway variant AB](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/decision_ab_merge_groove.png)

# References

[[1]](https://doi.org/10.1016/j.is.2021.101934): Flavio Corradini, Chiara Muzi, Barbara Re, Lorenzo Rossi, and Francesco Tiezzi.
BPMN 2.0 OR-Join Semantics: Global and local characterisation. Information Systems, 105:101934, March 2022.