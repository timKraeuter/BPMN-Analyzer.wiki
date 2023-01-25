We are using a simplified BPMN metamodel to explain our approach. The metamodel is shown below.
It describes how BPMN process models are structured, but we used a different model for the execution (see [[BPMN Execution Type Graph|BPMN Execution Type Graph]]).

![Simplified BPMN Metamodel](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/bpmn-metamodel.svg)

A BPMN process model is represented by a `Collaboration` that has `participants`
and `MessageFlow`s between `InteractionNode`s.
Each `participant` is a `Process` containing `FlowNode`s connected by `SequenceFlow`s.
A `FlowNode` is either an `Activity`, `Gateway`, or `Event`.
Many types of `Activitie`s, `Gateway`s, and `Event`s exist.
Activities represent certain tasks to be carried out during a process, while events may happen during the execution of these tasks. Furthermore, gateways model conditions, parallelizations, and synchronization.

The BPMN execution semantics are described using the concept of _tokens_, which is central in our formalization and can be found in the [[BPMN Execution Type Graph|BPMN Execution Type Graph]].