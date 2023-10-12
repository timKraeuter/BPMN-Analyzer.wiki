# Example BPMN model
Camunda explains link events well [here](https://docs.camunda.org/manual/7.18/reference/bpmn20/events/link-events/).

We use the following BPMN model to describe the formalization of BPMN `link event`s.

[![BPMN Process with link events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/link-event.svg)](https://github.com/timKraeuter/Rewrite_Rule_Generation/blob/master/documentation/wiki/models/link-event.bpmn)

# Example GT rules

![Rule for the Link 1 event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/link1_rule.svg)

The rule above shows the implementation of the Link Event _Link 1_, while the rule below shows the implementation of the Link Event _Link 2_.

![Rule for the Link 2 event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/link2_rule.svg)

# Rule Generation Template

![Rule Generation Template for Link Events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/link-events_template.svg)

Link throw events connect to link catch events with the same name (more precisely, the same event definition).
Thus, a link event rule deletes an incoming tokens to a link throw event and adds tokens to all outgoing sequence flows of connected link catch events.

# Example GT rules in Groove

![Groove Rule for the Link 1 event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/link1event_rule.png)

The example rules implement the Link Events _Link 1_ and _Link 2_ in Groove.
The rule above implements _Link 1_ adding two new tokens, while the rule below implements _Link 2_ adding one token.

![Groove Rule for the Link 2 event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/link2event_rule.png)