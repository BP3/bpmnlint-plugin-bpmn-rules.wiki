# Linting for Camunda BPMN files

## For Users

- [Getting Started](Getting-Started)
  - [Predefined rulesets](Predefined-Rulesets)
  - [Advanced rule selection](Advanced-settings-for-.bpmnlintrc-file)
  - [Camunda Versioning](Camunda-Versioning)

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
While every BPMN element has a unique technical ID, several global elements, such as Errors, Escalations, Messages, and Signals - rely on a readable Name for identification during execution. The Camunda Modeler frequently populates these name fields with a placeholder identifier that matches the auto-generated ID (e.g., `Error_0h09e3l`).

If these names are left as defaults, it becomes significantly harder for operators to manage the process in `Operate`. For example, an incident log showing a failure named `Error_16pj7t5` provides no business context, whereas a name like `InvalidCreditCard` allows for immediate troubleshooting.

The following rules ensure these critical communication elements are given significant, manually defined names to improve process visibility and maintainability.

- [`error-with-default-name`](error%E2%80%90with%E2%80%90default%E2%80%90name)
- [`escalation-with-default-name`](escalation%E2%80%90with%E2%80%90default%E2%80%90name)
- [`message-with-default-name`](message%E2%80%90with%E2%80%90default%E2%80%90name)
- [`process-with-empty-name`](process%E2%80%90with%E2%80%90empty%E2%80%90name)
- [`signal-with-default-name`](signal%E2%80%90with%E2%80%90default%E2%80%90name)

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

- [`activity-with-default-id`](activity%E2%80%90with%E2%80%90default%E2%80%90id)
- [`event-with-default-id`](event%E2%80%90with%E2%80%90default%E2%80%90id)
- [`gateway-with-default-id`](gateway%E2%80%90with%E2%80%90default%E2%80%90id)
- [`lane-with-default-id`](lane%E2%80%90with%E2%80%90default%E2%80%90id)
- [`message-flow-with-default-id`](message%E2%80%90flow%E2%80%90with%E2%80%90default%E2%80%90id)
- [`participant-with-default-id`](participant%E2%80%90with%E2%80%90default%E2%80%90id)
- [`process-with-default-id`](process%E2%80%90with%E2%80%90default%E2%80%90id)
- [`sequence-flow-with-default-id`](sequence%E2%80%90flow%E2%80%90with%E2%80%90default%E2%80%90id)
- [`subprocess-with-default-id`](subprocess%E2%80%90with%E2%80%90default%E2%80%90id)

### Deprecated

- [`artifact-with-default-id`](artifact%E2%80%90with%E2%80%90default%E2%80%90id)

## Validating connections

- [`exclusive-gateway-has-default-flow`](exclusive%E2%80%90gateway%E2%80%90has%E2%80%90default%E2%80%90flow)
- [`inclusive-gateway-has-default-flow`](inclusive%E2%80%90gateway%E2%80%90has%E2%80%90default%E2%80%90flow)

## Validating worker tasks

- [`no-job-worker-user-task-implementation-type`](no%E2%80%90job%E2%80%90worker%E2%80%90user%E2%80%90task%E2%80%90implementation%E2%80%90type)
- [`user-task-without-assignment-details`](user%E2%80%90task%E2%80%90without%E2%80%90assignment%E2%80%90details)
- [`activity‐without‐type`](activity%E2%80%90without%E2%80%90type)

## Miscellaneous

- [`variable-name-with-invalid-character`](variable%E2%80%90name%E2%80%90with%E2%80%90invalid%E2%80%90character)
- [`version-tag-not-set`](version%E2%80%90tag%E2%80%90not%E2%80%90set) (off by default)
