# Example BPMN model
We use the following BPMN model to describe the Formalization of BPMN message events.

![BPMN Process with message throw and catch events](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/message-event.svg)

The message throw event has two outgoing message flows.
The first message flow targets the message catch event in the _process M2_ and the second message flows targets a message start event in the _process M3_.

# Example GT rules

# Rule Generation Template

![Rule Generation Template for Message Throw and Catch Events](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/message_event_template.svg)

# Example GT rules in Groove

![Groove Rule to throw a message event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/message-event.png)

The rule above implements the message throw event of process M1 in Groove.
An M2 process gets a new message if it is currently waiting at the message catch event, while a new M3 process is started due to the message start event.

The rule below implements the message catch event of process M2 in Groove.
It consumes the received message, deletes all other messages (see `!=` and `forAll`), and moves the token to the outgoing flow of the message catch event.

![Groove Rule to catch a message event](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/message-event-catch.png)