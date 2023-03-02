# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `event-based gateway`s.


[![BPMN Process with an event based gateway followed by a message catch event, receive task, and signal catche event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/event-based-gateway.svg)](https://github.com/timKraeuter/Rewrite_Rule_Generation/blob/master/documentation/wiki/models/event-based-gateway.bpmn)

# Example GT rules
![Rule to start the event-based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/eventg_rule.svg)


# Rule Generation Template

![Rule template to start a event based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/event-based-gateway_template.svg)

Event-based gateways are implemented by the simple rule generation template above.
The key to implementing event-based gateways is to change the rule generation for flow nodes connected by outgoing sequence flows.

For example, the message intermediate catch event (`MICE`) generation will be adopted (see [[Message Event|Message Event]]).
Instead of consuming a token at the incoming sequence flow, the rule will consume a token at the event-based gateway.
Similarly, all other rules are adopted. You can download the BPMN model above and run the generation [here](https://bpmnanalyzer.whitefield-c9fed487.northeurope.azurecontainerapps.io/).

# Example GT rules in Groove


![Groove rule to start the event based gateway](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/eventg_groove_rule.png)