# Linting for Camunda BPMN files

## For Users

- [Getting Started](Recommended-.bpmnlintrc-settings-for-getting-started)
  - [Predefined rulesets](Predefined-Rulesets)
  - [Advanced rule selection](Advanced-settings-for-.bpmnlintrc-file)

## For Rule Developers

- [How to write new rules for this package](How-to-write-new-rules)
- [How to write tests for rules in this package](How-to-write-tests-for-rules)

# The BP3 rules
We have sub-divided the rules into the following categories

- [Validating names](#validating-names)
- [Validating IDs](#validating-ids)
- [Validating connections](#validating-connections)
- [Validating worker tasks](#validating-worker-tasks)
- [Miscellaneous](#miscellaneous)

## Validating names

- [`error-with-default-name`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/error%E2%80%90with%E2%80%90default%E2%80%90name) - Unapproved
- [`escalation-with-default-name`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/escalation%E2%80%90with%E2%80%90default%E2%80%90name) - Unapproved
- [`message-with-default-name`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/message%E2%80%90with%E2%80%90default%E2%80%90name) - Unapproved
- [`process-with-default-name`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/process%E2%80%90with%E2%80%90default%E2%80%90name) - Unapproved
- [`signal-with-default-name`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/signal%E2%80%90with%E2%80%90default%E2%80%90name) - Unapproved
- [`variable-name-with-invalid-character`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/variable%E2%80%90name%E2%80%90with%E2%80%90invalid%E2%80%90character) - Unapproved

## Validating IDs
Having unique IDs for individual BPMN elements is a necessary aspect of the underlying BPMN implementation. 
To support this the Camunda Modeler(s) helps out by providing a randomized unique ID, e.g. `Process_1cv8yt3` for each BPMN element. 
(Expressed as a regular expression that would be something like `[A-Z][A-Za-z]+_\d[a-z0-9]{6}`.)
If these IDs were only ever used "internally" then it probably wouldn't matter but, unfortunately for us, `Operate` tends to use
these IDs in the UI rather than corresponding names (where those are available) making it rather difficult in many cases to relate
what you are looking at in `Operate` to what it comes from in `Modeler`. This situation is improved dramatically by giving "meaningful"
names to process elements, e.g. instead of relying on the default ID `Process_1cv8yt3`, change the ID to `Process_ProcessWithMeaningfulName`.

Many organisations will develop their own naming conventions as part of their coding standards and where they do then they will need to 
write their own rules to enforce them.
In the absence of specific naming conventions the rules provided here will at least identity element IDs that still have Camunda default 
names and thus offer the user the opportunity to provide a more meaningful name (hopefully that adheres to local naming conventions) in its 
place.

Although we tried to have a rule that 'might' suit everyone (see `artifact-with-default-id` below)
what we eventually realised is that there is no one-size-fits-all here. So, instead we have provided 
individual rules for each element type so that you can apply them in the way(s) that work for you.

- [`activity-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/activity%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`event-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/event%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`gateway-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/gateway%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`lane-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/lane%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`message-flow-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/message%E2%80%90flow%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`participant-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/participant%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`process-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/process%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`sequence-flow-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/sequence%E2%80%90flow%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved
- [`subprocess-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/subprocess%E2%80%90with%E2%80%90default%E2%80%90id) - Unapproved

### Deprecated

- `artifact-with-default-id` - Unapproved

## Validating connections

- [`exclusive-gateway-has-default-flow`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/exclusive%E2%80%90gateway%E2%80%90has%E2%80%90default%E2%80%90flow) - Unapproved
- [`inclusive-gateway-has-default-flow`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/inclusive%E2%80%90gateway%E2%80%90has%E2%80%90default%E2%80%90flow) - Unapproved

## Validating worker tasks

- [`no-job-worker-user-task-implementation-type`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/no%E2%80%90job%E2%80%90worker%E2%80%90user%E2%80%90task%E2%80%90implementation%E2%80%90type)
- [`user-task-without-assignment-details`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/user%E2%80%90task%E2%80%90without%E2%80%90assignment%E2%80%90details) - Unapproved

## Miscellaneous

- [`variable-name-with-invalid-character`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/variable%E2%80%90name%E2%80%90with%E2%80%90invalid%E2%80%90character) - Unapproved
