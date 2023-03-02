# Introduction

Business Process Modeling Notation (BPMN) is a widely used standard notation to define intra- and
inter-organizational workflows.
However, the informal description of the BPMN execution semantics leads to different interpretations
of BPMN constructs and difficulties in checking behavioral properties.
Thus, we propose a formalization that, compared to other approaches, covers
most of the BPMN features.
The following figure gives an overview of the supported BPMN features and is compared to other
approaches in
the [next section](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki#feature-support-comparison)
.

![Overview of the supported BPMN features](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/feature-overview.svg)

In this wiki, we will explain our formalization using **graph-transformation systems**.
Concretely, we are using [Groove](https://groove.ewi.utwente.nl/) to run the graph transformation
systems.

We are using attributed graph-transformation (GT) rules in our approach. The type graph to represent
running BPMN instances is described
in [[BPMN Execution Type Graph|BPMN Execution Type Graph]].
Besides the type graph for execution, we use a simplified [[BPMN Metamodel|BPMN Metamodel]] to
represent the structure of BPMN process models.

# Feature support comparison

Below, you can find a table comparing the supported BPMN features of **Van Gorp [1]** and *
*Corradini [2]** to our work (adopted from [1]).
Furthermore, we have implemented a
comprehensive [test suite](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Test-Suite)
to test our implementation of the BPMN features.

| Feature                                                                                                      | Van Gorp [1] | Corradini [2] | Houhou [3] | This work |
|--------------------------------------------------------------------------------------------------------------|--------------|---------------|------------|-----------|
|                                                                                                              |              |               |            |           |
| _Instantiation and termination_                                                                              |              |               |            |           |
| [Start event instantiation](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Start-and-End-Event) | X            | X             | X          | X         |
| Exclusive event-based gateway instantiation                                                                  | X            |               |            | X         |
| Parallel event-based gateway instantiation                                                                   |              |               |            |           |
| [Receive task instantiation](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Receive-Task)       |              |               |            | X         |
| [Normal process completion](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Start-and-End-Event) | X            | X             | X          | X         |
| _Activities_                                                                                                 |              |               |            |           |
| [Activity](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Activity)                             | X            | X             | X          | X         |
| [Subprocess](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Subprocess)                         | X            |               | X          | X         |
| Ad-hoc subprocesses                                                                                          |              |               |            |           |
| Loop activity                                                                                                | X            |               |            |           |
| Multiple instance activity                                                                                   |              |               |            |           |
| _Gateways_                                                                                                   |              |               |            |           |
| [Parallel gateway](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Parallel-Gateway)             | X            | X             | X          | X         |
| [Exclusive gateway](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Exclusive-Gateway)           | X            | X             | X          | X         |
| [Inclusive gateway (split)](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Inclusive-Gateway)                                                                                    | X            | X             | X          | X         |
| [Inclusive gateway (merge)](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Inclusive-Gateway)                                                                                    | X            |               | X          | X         |
| [Event-based gateway](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Event-based-gateway)       |              | X             | X          | X         |
| Complex gateway                                                                                              |              |               |            |           |
| _Events_                                                                                                     |              |               |            |           |
| [None events](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Start-and-End-Event)               | X            | X             | X          | X         |
| [Message events](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Message-Event)                  | X            | X             | X          | X         |
| Timer Events                                                                                                 |              |               | X          |           |
| Escalation Events                                                                                            |              |               |            | X         |
| Error Events                                                                                                 | X            |               |            | X         |
| Cancel Events                                                                                                | X            |               |            |           |
| Compensation Events                                                                                          | X            |               |            |           |
| Conditional Events                                                                                           |              |               |            |           |
| [Link events](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Link-Event)                        | X            |               |            | X         |
| Signal Events                                                                                                | X            |               |            | X         |
| Multiple Events                                                                                              |              |               |            |           |
| [Terminate events](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Terminate-End-Event)          | X            | X             | X          | X         |
| Boundary Events                                                                                              | X            |               | X          | X         |
| Event subprocess                                                                                             |              |               |            | X         |

# References

[1]: Van Gorp, P., Dijkman, R.: A visual token-based formalization of BPMN 2.0 based on in-place
transformations. Information and Software Technology 55(2), 365–394 (Feb
2013). https://doi.org/10.1016/j.infsof.2012.08.014

[2]: Corradini, F., Fornari, F., Polini, A., Re, B., Tiezzi, F., Vandin, A.: A formal approach for
the analysis of BPMN collaboration models. Journal of Systems and Software 180, 111007 (Oct
2021). https://doi.org/10.1016/j.jss.2021.111007

[3]: Houhou, S., Baarir, S., Poizat, P., Qu ́einnec, P., Kahloul, L.: A First-Order Logic
verification framework for communication-parametric and time-aware BPMN collaborations. Information
Systems 104, 101765 (Feb 2022).
https://doi.org/10.1016/j.is.2021.101765