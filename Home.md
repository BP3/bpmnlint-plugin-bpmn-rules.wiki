# Linting for Camunda BPMN files

## For Users

- [Getting Started](Recommended-.bpmnlintrc-settings-for-getting-started)
  - Predefined rulesets
- [Advanced rule selection](Advanced-settings-for-.bpmnlintrc-file)

## For Rule Developers

- [How to write new rules for this package](How-to-write-new-rules)
- [How to write tests for rules in this package](How-to-write-tests-for-rules)

# The BP3 rules
May want to sub-divide these rules into groups!

## Validating names

- `variable-name-with-invalid-character`

## Validating IDs
Although we tried to have a rule that 'might' suit everyone (see `artifact-with-default-id` below)
what we eventually realised is that there is no one-size-fits-all here. So, instead we have provided 
individual rules for each element type so that you can apply them in the way(s) that work for you.

- `event-with-default-id`
- `gateway-with-default-id`
- `lane-with-default-id`
- `participant-with-default-id`
- [`process-with-default-id`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/process%E2%80%90with%E2%80%90default%E2%80%90id)
- `sequence-flow-with-default-id`
- `subprocess-with-default-id`

### Deprecated

- `artifact-with-default-id`

## Validating connections

- `exclusive-gateway-has-default-flow`

## Validating worker tasks

- `no-job-worker-user-task-implementation-type`
- `user-task-without-assignment-details`

## Miscellaneous

- `variable-name-with-invalid-character`
