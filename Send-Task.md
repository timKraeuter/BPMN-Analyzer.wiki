# Example BPMN model
We use the following BPMN model to describe the formalization of BPMN `send task`s (STs).

![BPMN Process with two send tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/send-task.svg)

# Example GT rules

![Start of the send task rule](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/send_task_start_rule.svg)

An example rule to start a send task is shown above, while the rule below shows the ending of a send task, which leads to a message creation.

![End of the send task rule](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/send_task_end_rule.svg)

# Rule Generation Template

The message sending of `ST`s is similar to [[message events|Message Event]] and is explained there in full detail.
The rule generation template below only shows how `ST`s interact with `MICE`.

![Rule Generation Template for send tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/send_task_template.svg)

# Example GT rules in Groove

![Groove Rule to start a send task](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/send_start_groove_rule.png)

The rule above implements the start of the `ST` _Send_1_ in Groove by moving a token from an incoming sequence flow onto the task.

The rule below implements the end of the `ST` _Send_1_ in Groove by moving the token out from the task and optionally sending a message to process _p2_ if it is waiting (see optional `exists` quantifier).

![Groove Rule to end a send task](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/send_end_groove_rule.png)