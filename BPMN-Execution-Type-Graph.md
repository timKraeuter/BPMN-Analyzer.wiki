We are using typed GT rules in our approach. The type graph is shown as a class diagram and in groove syntax below.

# Type Graph as a class diagram

![Type Graph as class diagram](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/bpmn_semantics-typegraph.svg)

We use `ProcessSnapshot` to denote a running BPMN process with a specific token distribution that describes one state during execution.
Every `ProcessSnapshot` has a set of tokens, incoming messages, and subprocesses.
A `ProcessSnapshot` has the state `Terminated` if it has neither tokens nor subprocesses.
Otherwise, it has the state `Running`.
A `Token` has an `elementID`, which points to the BPMN `Activity` or the `SequenceFlow` at which it is located.
A `Message` has an `elementID` pointing to a `MessageFlow`.

## Examples in abstract and concrete syntax example

![Example Abstract Syntax](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/abstract_syntax.svg)

Above, you can see an example instantiation of the type graph as an object diagram.
There is one `ProcessSnapshot` in the state `Running`, which holds a `Token` at the element with the id _A_.

![Example Concrete Syntax](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/bpmn_semantics-wiki.svg)

Above, you can see the same instantiation now using the **concrete syntax** depicted in clouds.
The green circle at the top left of the process model represents the `ProcessSnapshot` and the green circle with one inside at the bottom left of activity A that there is one token located at this activity.

# Type Graph in Groove

![Type Graph in Groove](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/typegraph.png)

The Groove type graph corresponds to the class diagram above. Only the two associations `elementID` are renamed to `position`.
The enumeration `ProcessState` is implemented using an abstract type with two inheriting types.

## Groove example

![Groove Example](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/groove_sample.png)

Above, you can see the same `ProcessSnapshot` as earlier but now using the **Groove syntax**.