### Overview
The plugin provides Camunda-specific versioned configurations (e.g., camunda-8-7, camunda-8-8). These allow you to lint your BPMN processes against the specific constraints of the Camunda platform version you are targeting. 

### How it Works
The configurations use an accumulative approach to rule application:
* Foundation: The `recommended` ruleset serves as the primary baseline for all versioned configs.
* The Chain: Rules are inherited in a progression: `camunda-8-8` inherits from `camunda-8-7`, which inherits from `camunda-8-6`, which in turn builds on `recommended`.
* Implementation: In the code, we use a `ruleArrays` object to manage these sets. We use the JavaScript spread operator (`...`) and `.filter()` to ensure that specific rules are overridden while preserving the rest of the inherited baseline.

### Version-Specific Behavior 
Versions allow us to precisely adjust rule severity as the platform evolves, particularly for migration paths:

`no-job-worker-user-task-implementation-type:`
* In 8.6, this is set to `off` to allow users a transition period during migration to Zeebe User Tasks.
* In 8.7+, this is escalated to an `error` as the platform moves to enforce native implementations.

`user-task-without-assignment-details:` This is a `warn` in the `recommended` baseline but can be escalated in versioned configs to support stricter requirements.


### Usage
To target a specific version, add it to your `.bpmnlintrc` file. You do not need to include `recommended` manually, as it is already included.
```JSON
{
  "extends": [
    "plugin:bpmn-rules/camunda-8-8"
  ]
}
```
