### Overview
The plugin provides rulesets that are specific to Camunda versions (e.g., camunda-8-9, camunda-8-10). These allow you to lint your BPMN processes against the specific constraints of the Camunda platform version you are targeting. 

### How it Works
The configurations use a structured, evolutionary approach to manage rules:
* The Foundations(`-base`): All rules are initially defined in `recommended-base` and `strict-base`. These serve as the "immutable" starting points.
* The Chain: Versions follow the platform's actual release evolution. Rules are inherited and modified in a progression:
`8.5` $\rightarrow$ `8.6` $\rightarrow$ `8.7` $\rightarrow$ `8.8` $\rightarrow$ `8.9` $\rightarrow$ `8.10`.
* Implementation: The code uses a `ruleArrays` object to manage these sets. By using the JavaScript spread operator (`...`) and `.filter()`, we ensure that each version builds directly on the logic of the previous one while applying specific overrides.
* The Alias: The standard `recommended` and `strict` configurations are aliases for the latest version (currently `camunda-8-10`).

### Version-Specific Behavior 
Versions allow us to precisely adjust rule severity as the platform evolves, particularly for migration paths:

**Rule**`no-job-worker-user-task-implementation-type`:
* camunda-8-5: Set to `info` to introduce the new native implementation.
* camunda-8-6: Set to `warn` to signal the deprecation of Job Workers for User Tasks.
* camunda-8-7 onwards (8-7 to 8-10): Escalated to `error` as the platform enforces native implementations.

**Rule**`user-task-without-assignment-details`: 
* Up to camunda-8-7: Functions as a `warn` or `error` to ensure tasks aren't unassigned.
* camunda-8-8 onwards (8-8 to 8-10): Explicitly set to `off`. This supports the introduction of Task Listeners, where assignments are often handled dynamically at runtime rather than statically in the BPMN.

### Usage
To target a specific version, add it to your `.bpmnlintrc` file.

**Using the Latest Version:**
```JSON
{
  "extends": [
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/strict"
  ]
}
```

**Targeting a Specific Version(ex., camunda-8-6):**
```JSON
{
  "extends": [
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/camunda-8-6-recommended"
  ]
}
```
