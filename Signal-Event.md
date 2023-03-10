# Example BPMN model
Camunda explains signal events well [here](https://docs.camunda.org/manual/7.18/reference/bpmn20/events/signal-events/).

We use the following BPMN model to describe the formalization of BPMN signal events.

[![BPMN Process with signal events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/signal-event.svg)](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/models/signal-event.bpmn)


# Example GT rules

![Rule to execute throw1](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/signal_rule_throw_1.svg)

The rule above implements the signal intermediate throw event (`SITE`) _throw 1_.
It starts two new processes since it interacts with two signal start events (`SSEs`).

The rule below implements the `SITE` _throw 2_.
It triggers the two signal intermediate catch events (`SICEs`) _catch 2_.
Thus, any waiting tokens (`forAll` quantification) are moved through the `SICE`.

![Rule to execute throw2](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/signal_rule_throw_2.svg)

# Rule Generation Template

The rule generation templates below show how `SITEs` are implemented.
The signal behavior is the same for signal end events `SEEs`.
A `SITE` can trigger any matching `SICE` with the same signal event definition (here, we use the same name to indicate this).

The first rule generation template describes how all matching `SICEs` are triggered.
The second rule generation template shows how new processes are started if matching `SSE` are present.

![Rule generation templates for signal events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/signal_rule_template.svg)

# Example GT rules in Groove

![BPMN Process with signal events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/signal_event_groove_rule_throw1.png)

The rule above implements the `SITE` _throw 1_.
It starts two new processes since it interacts with two `SSEs`.

The rule below implements the `SITE` _throw 2_.
It triggers the two `SICEs` _catch 2_.
Thus, any waiting tokens (`forAll` quantification) are moved through the `SICE`.

![BPMN Process with signal events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/signal_event_groove_rule_throw2.png)