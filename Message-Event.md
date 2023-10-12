# Example BPMN model
Camunda explains message events well [here](https://docs.camunda.org/manual/7.18/reference/bpmn20/events/message-events/).

We use the following BPMN model to describe the Formalization of BPMN message events.

[![BPMN Process with message throw and catch events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/message-event.svg)](https://github.com/timKraeuter/Rewrite_Rule_Generation/blob/master/documentation/wiki/models/message-event.bpmn)

The message intermediate throw event (`MITE`) has two outgoing message flows.
The first message flow targets the message intermediate catch event (`MICE`) in the _process M2_, and the second message flows targets a message start event (`MSE`) in the _process M3_.

# Example GT rules

![Rule to throw a message event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/3e193658a155c2f8e861058ca6b728adbe874185/artifacts/figures/wiki/message-event-rule.svg)

The rule above implements the `MITE` of process M1.
An M2 process gets a new message if it waits at the `MICE` (see optional part), while a new M3 process is started due to the `MSE`.

The rule below implements the `MICE` of process M2.
It consumes the received message and moves the token to the outgoing flow of the `MICE`.

![Rule to catch a message event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/97f27a9b89ab3f21ba99ba67fe0381f5d1d65c6c/artifacts/figures/wiki/message-event-catch.svg)

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].
Sending messages is similar to [[Send Task|Send Task]], while receiving messages is similar to [[Receive Task|Receive Task]].

![Rule Generation Template for Message Throw and Catch Events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/message_event_template.svg)

The **first rule** template describes how `MITE`s interact with `MICE`.
A `MITE` deletes an incoming token and adds a token at each outgoing sequence flow.
In addition, it sends one message to each waiting process by adding it to the incoming messages of the process.
However, sending each message is **optional**, meaning that if a process is not ready to consume a message immediately, the message is not added.

The **second rule** shows how `MITE`s trigger new processes when interacting with `MSE`.
For each receiving `MSE`, a new process snapshot with one token at each outgoing sequence flow is added.
It is worth noting that a `MITE` can interact with `MICE`s and `MSE` _simultaneously_, as in the example BPMN model above.
Furthermore, it can also interact with `RT`s , see [[Receive Task|Receive Task]].
Thus, the corresponding rule generation templates can be mixed, i.e., messages can be sent and processes instantiated by one `MITE`.
We only separated message throw behavior into multiple templates for presentation purposes.

The **third rule** shows how `MICE` are triggered by incoming messages.
Thus, one rule is generated for each incoming message flow.
A `MICE` deletes an incoming message and token while adding a token at each outgoing sequence flow.

# Example GT rules in Groove

![Groove Rule to throw a message event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/message-event.png)

The rule above implements the `MITE` of process M1 in Groove.
An M2 process gets a new message if it waits at the `MICE` (see the optional `exists`), while a new M3 process is started due to the `MSE`.

The rule below implements the `MICE` of process M2 in Groove.
It consumes the received message, deletes all other messages (see `!=` and `forAll`), and moves the token to the outgoing flow of the `MICE`.

![Groove Rule to catch a message event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/message-event-catch.png)