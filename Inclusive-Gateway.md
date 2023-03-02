# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `inclusive gateway`s.

![BPMN Process with inclusive gateways](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/inclusive_gateway.svg)

Currently, our implementation only covers well-formed BPMN models with two corresponding inclusive gateways, as in the example model.
Other problematic situations lead to much more involved and slower-running implementations or other restrictions on the models (see [[1]](https://doi.org/10.1016/j.is.2021.101934)).

Generally, we agree with Camunda that inclusive gateways should be avoided when modeling BPMN models (see the explanation and better alternative [here](https://github.com/bpmn-io/bpmnlint/blob/master/docs/rules/no-inclusive-gateway.md)).

# Example GT rules



# Rule Generation Template



# Example GT rules in Groove

# References

[[1]](https://doi.org/10.1016/j.is.2021.101934): Flavio Corradini, Chiara Muzi, Barbara Re, Lorenzo Rossi, and Francesco Tiezzi.
BPMN 2.0 OR-Join Semantics: Global and local characterisation. Information Systems, 105:101934, March 2022.