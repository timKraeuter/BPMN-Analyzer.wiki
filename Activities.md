# Example BPMN model
We use the following BPMN model to describe the Formalization of BPMN activities.

![BPMN Process with two tasks](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/sequential-tasks.svg)

# Example GT rule

![Rule to start Activity A](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/sequential-tasks_start.svg)

![Rule to end Activity A](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/sequential-tasks_end.svg)

The rule above implements _Activity A_ in the shown BPMN model.
It only shows the parts of the BPMN model where tokens are located before or after rule application.
All other parts of the given BPMN process model are not shown for better presentation.

Furthermore, the rules only match tokens with certain positions, not the structure of the given BPMN process model (as seen in the Groove rules below).
This keeps the graphs as small as possible during rewriting, leading to faster rule matching.

# Rule Generation Template

![Rule Generation Template for Activities](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/activity_template.svg)

Rules for activities are generated following the schema shown in the rule generation template above.
One rule is generated for each incoming sequence flow to start the activity by deleting an incoming token.
Furthermore, one rule is generated to end the activity by deleting its token and adding a token to each outgoing sequence flow.

# Example GT rule in Groove

![Groove Rule to start Activity A](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/A_start.png)

![Groove Rule to end Activity A](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/A_end.png)

The example rules above implement _Activity A_ in Groove. The first rule starts the activity, while the second rule ends the activity.