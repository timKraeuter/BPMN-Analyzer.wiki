# Example BPMN model
Camunda explains terminate end events well [here](https://docs.camunda.org/manual/7.18/reference/bpmn20/events/terminate-event/).

We use the following BPMN model to describe the formalization of BPMN `terminate end event`s.

[![BPMN Process with a terminate end event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/terminate_end_event.svg)](https://github.com/timKraeuter/Rewrite_Rule_Generation/blob/master/documentation/wiki/models/terminate-end-event.bpmn)

# Example GT rules

![Rule to trigger the terminate end event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/terminate_end_event_rule.svg)

The rule above implements the `terminate end event` by consuming an incoming token and terminating the process.
In addition, any other tokens of the process are deleted (see `forAll` quantifier).
Furthermore, all subprocesses are terminated, which is not shown in the figure.
Check the groove rule [below](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Terminate-End-Event#example-gt-rule-in-groove) to see how we implemented this using universal quantifiers.

# Rule Generation Template

The formulas in the rule generation templates use the [[BPMN Metamodel|BPMN Metamodel]].

![Rule Generation Template for terminate end events](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/terminate_end_event_template.svg)


Rules for `terminate end event`s are generated following the schema shown in the rule generation template above.
One rule is generated for each incoming sequence flow, which terminates the process and deletes an incoming token.
In addition, all other tokens are deleted (see `forAll` quantifier).
Furthermore, all subprocesses are terminated, which is currently not shown in the figure.
Check the groove rule [below](https://github.com/timKraeuter/Rewrite_Rule_Generation/wiki/Terminate-End-Event#example-gt-rule-in-groove) to see how we implemented this using universal quantifiers.

# Example GT rule in Groove

![Groove Rule for the terminate end event](https://raw.githubusercontent.com/timKraeuter/Rewrite_Rule_Generation/master/documentation/wiki/terminate_ende_event_groove_rule.svg)

The rule above implements the `terminate end event` in the example BPMN model in Groove.
The upper part of the rule consumes an incoming token and terminates the process.
Furthermore, all other tokens are deleted using a `forAll` quantifier.
The lower part of the rule in the orange rectangle terminates all subprocesses, meaning deleting them and any of their tokens and messages using `forAll` quantifiers.