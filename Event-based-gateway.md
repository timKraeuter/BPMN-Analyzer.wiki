# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `event-based gateway`s.


[![BPMN Process with an event based gateway followed by a message catch event, receive task, and signal catche event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/event-based-gateway.svg)](https://github.com/timKraeuter/Rewrite_Rule_Generation/blob/master/documentation/wiki/models/event-based-gateway.bpmn)

# Example GT rules
![Rule to start the event-based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/eventg_rule.svg)

The rule above starts the event-based gateway by moving an incoming token on the gateway.
More is not needed to implement the event-based gateway since we change the rules for subsequent flow nodes (see explanation below).

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].

![Rule template to start a event based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/event-based-gateway_template.svg)

Event-based gateways are implemented by the simple rule generation template above.
The key to implementing event-based gateways is to change the rule generation for flow nodes connected by outgoing sequence flows.

For example, the message intermediate catch event (`MICE`) generation will be adopted (see [[Message Event|Message Event]]).
Instead of consuming a token at the incoming sequence flow, the rule will consume a token at the event-based gateway.
Similarly, all other rules are adopted. You can download the BPMN model above and run the generation [here](https://bpmnanalyzer.whitefield-c9fed487.northeurope.azurecontainerapps.io/).

# Example GT rules in Groove


![Groove rule to start the event based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/eventg_groove_rule.png)

The example rules above implement the _event-based gateway eventG_ in Groove.
The rule below shows the implementation of the `MICE` r_msg1, which changed due to being located after the event-based gateway.

![Groove rule to catch a message after an event-based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/ev_gateway_message_catch_groove.png)