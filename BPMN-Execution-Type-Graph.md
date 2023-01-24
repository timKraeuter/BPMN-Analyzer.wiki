We are using typed GT rules in our approach. The type graph is shown as a class diagram and in groove syntax below.

# Type Graph as a class diagram

![Type Graph as class diagram](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/bpmn_semantics-typegraph.svg)

We use `ProcessSnapshot` to denote a running BPMN process with a specific token distribution that describes one state during execution.
Every `ProcessSnapshot` has a set of tokens, incoming messages, and subprocesses.
A `ProcessSnapshot` has the state `Terminated` if it has neither tokens nor subprocesses.
Otherwise, it has the state `Running`.
A `Token` has an `elementID`, which points to the BPMN `Activity` or the `SequenceFlow` at which it is located.
A `Message` has an `elementID` pointing to a `MessageFlow`.

## Concrete syntax example

![Example Abstract Syntax](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/abstract_syntax.svg)

![Example Concrete Syntax](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/bpmn_semantics-wiki.svg)

# Type Graph in Groove

![Type Graph in Groove](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/typegraph.png)

The Groove type graph corresponds to the class diagram above. Only the two associations `elementID` are renamed to `position`.
The enumeration `ProcessState` is implemented using an abstract type with two inheriting types.

## Groove example

![Groove Example](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/groove_sample.png)