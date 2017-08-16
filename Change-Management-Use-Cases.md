The table below indicates the change scenarios that have been implement in the decision-tree-change module:

| Name | Description |
| ---- | ----------- |
| Add a new Rule | Addition of a new rule (not in rule set) with drivers and outputs |
| Add a new value group	| Adds a new value group (not in rule set) to group drivers and derives the associated rule changes (by rule code and rule driver name). Will not apply any changes to the rules if no rules are found | 
| Change rule start and/or end date | Amend rule (segment) duration for the given change period. The change will not be derived if one of the drivers is a value group and that value group is not active for the change period. |
| Change rule drivers and outputs | Change rule drivers and outputs for a given change period |
| Change rule drivers | Change rule drivers for a given change period |
| Change outputs | Change rule outputs for a given change period |
| Change value group start and/or end date | Change the range of a value group and derive the associated rule changes. No rule changes will be made if no rules are affected. |
| Change value group drivers | Change the value group drivers for a given change period and derive the associated rule changes. No rule changes will be made if no rules are affected. | 
| Add an existing value group to rule(s) | Modifies the rule set using the value group (by rule code and rule driver name) - an exception is thrown if there are no rules changed as a change is expected to be made. |
| Amend a rule and value group	| Multiple changes for the same rules or value groups are not allowed within the same change (validation required when applying changes to rules and groups) |
| Remove a rule | Removal of a rule (or segment) from a rule set |
| Remove a value group | Remove an existing value group (segment) from the rule set - check made to ensure that the value group is not being used by any rules in the rule set |
