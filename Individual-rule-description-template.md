# Rule Name

- Rule Description

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

## Code example(s) that will trigger the rule

- Could just be an XML fragment, or
- Could be a screenshot from Modeler

## Fixed version(s) of the code that triggers the rule

- Could just be an XML fragment, or
- Could be a screenshot from Modeler

-----------
`process-with-default-id`
This rule ensures that the `bpmn:Process` element is assigned a meaningful, technical ID instead of using the auto-generated hash provided by the modeler (e.g., Process_1s1qrpb).

Rationale: While the "Name" attribute is for business stakeholders, the ID is the primary key for the execution engine. When monitoring processes in technical logs, databases, or tools like Camunda Operate, a default ID makes it nearly impossible to identify which process is being executed or where an error occurred. Enforcing significant IDs ensures technical traceability and cleaner integration with external systems.

Rulesets:
All:
Recommended:

Code example(s) that will trigger the rule
`XML`
`<bpmn:process id="Process_1s1qrpb" isExecutable="true">`
  `</bpmn:process>`

Fixed version(s) of the code that triggers the rule
`XML`
`<bpmn:process id="ReviewRequest_Process" isExecutable="true">`
  `</bpmn:process>`

----------
`process-with-default-name`
This rule ensures that the `bpmn:Process` element is assigned a meaningful, descriptive name instead of using the auto-generated hash provided by the modeler (e.g., Process_1s1qrpb).

Code example(s) that will trigger the rule
`XML`
`<bpmn:process id="Process_1s1qrpb" isExecutable="true" />`
`<bpmn:process id="Process_1s1qrpb" name="" isExecutable="true" />`

Fixed version(s) of the code that triggers the rule
`XML`
`<bpmn:process id="Process_1s1qrpb" name="Review Request Process" isExecutable="true">`
  `</bpmn:process>`

