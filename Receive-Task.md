# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `receive task`s (RTs).

![BPMN Process with message throw and receive tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/receive-task.svg)

The message intermediate throw event (`MITE`) has two outgoing message flows.
The first message flow targets the receive task (`RT`) in the _process M2_, and the second message flows targets an instantiating `RT` in the _process M3_.
The behavior of `RT`s is very similar to message events, see [[Message Event|Message Event]].

# Example GT rules

![Rule to throw a message event to RTs](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/message-event-rule-RT.svg)

The rule above implements the `MITE` of process M1.
An M2 process gets a new message if it waits at the `RT` (see optional part), while a new M3 process is started due to the instantiating `RT`.

The rule below implements the start of the `RT` of process M2.
It consumes the received message and moves the token onto the `RT`.

![Rule to start a RT](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/receive-task_start_rule.svg)

The rule below ends the `RT`.
It is identical to the [[Activities|Activities]] end rule.

![Rule to end a RT](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/receive-task_end_rule.svg)

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].
Receiving messages is similar to [[Message Event|Message Event]].

![Rule template for receive tasks and sending to receive tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/RT_template.svg)

The **first rule** template describes how `MITE`s interact with `RT`s.
A `MITE` deletes an incoming token and adds a token at each outgoing sequence flow.
In addition, it sends one message to each waiting process by adding it to the incoming messages of the process.
However, sending each message is **optional**, meaning that if a process is not ready to consume a message immediately, the message is not added.

The **second rule** shows how `MITE`s trigger new processes when interacting with `RT`s that are _instantiating_.
For each `RT`, a new process snapshot with one token at each outgoing sequence flow is added.
It is worth noting that a `MITE` can interact with `RT`s, instantiating `RT`s _simultaneously_, as in the example BPMN model above.
Furthermore, it can also interact with `MICE` and `MT`, see [[Message Event|Message Event]].
Thus, the corresponding rule generation templates can be mixed, i.e., messages can be sent and processes instantiated by one `MITE`.
We only separated message throw behavior into multiple rule templates for presentation purposes.

The **third rule** shows how `RT`s are triggered by incoming messages.
Thus, one rule is generated for each incoming message flow.
A `RT` deletes an incoming message and moves the incoming token onto itself.

# Example GT rules in Groove

![Groove Rule to throw a message event to receive tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/b661962ac33e9be737ab8689cdfd04afb1e8398f/artifacts/figures/wiki/message_throw_RT.png)

The rule above implements the `MITE` of process M1 in Groove.
An M2 process gets a new message if it waits at the `RT` (see the optional `exists`), while a new M3 process is started due to the instantiating `RT`.

![Groove Rule to start receive task RT2](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/RT2_start.png)

The rule above implements the start of the _RT2_, consuming an incoming message and moving the incoming token on the `RT`.
Besides, the message consumption the rule is identical to the start rule for [[Activities|Activities]].
In addition, the rule below ends the _RT2_.
It is identical to end rules for [[Activities|Activities]].

![Groove Rule to end receive task RT2](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/RT2_end.png)

The rule below ends the _RT3_.
There is no start rule for _RT3_ since the `RT` has no incoming sequence flows and is specified as _instantiating_.
As you can see in the first rule above, for the `MITE`, a new process instance of M3 with a token at _RT3_ is created.

![Groove Rule to end receive task RT3](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/RT3_end.png)