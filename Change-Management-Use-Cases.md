The table below indicates the change scenarios that have been implement in the decision-tree-change module:

| Name | Description |
| ---- | ----------- |
| Add a new Rule | Addition of a new rule (not in rule set) with drivers and outputs |
| Add a new value group	| Adds a new value group (not in rule set) to group drivers and derives the associated rule changes (by rule code and rule driver name). Will not apply any changes to the rules if no rules are found | 
| Change rule start and/or end date | Amend rule (segment) duration for the given change period. The change will not be derived if one of the drivers is a value group and that value group is not active for the change period. |
