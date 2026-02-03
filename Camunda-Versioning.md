### Overview
The plugin provides Camunda-specific versioned configurations (e.g., camunda-8-7, camunda-8-8). These allow you to lint your BPMN processes against the specific constraints of the Camunda platform version you are targeting. 

### How it Works
The configurations use a "layered" approach to rule application:
* Foundation: The `recommended` ruleset serves as the primary baseline for all versioned configs.
* The Chain: Rules are merged such that `camunda-8-7` and `camunda-8-8` inherit all rules currently defined in recommended.
* Implementation: In the code, we iterate through `versionedConfigs` and use the JavaScript spread operator to merge `recommendedRules` with any version-specific overrides.

### Version-Specific Behavior (e.g., User Tasks)
Versions allow us to adjust rule severity as the platform evolves. For example:
`user-task-without-assignment-details: `This is a `warn` in the `recommended` baseline.
* Future Versions: As requirements change (like the shift in 8.8), we can override this specific rule to an `error` or `off` within the versioned config without affecting users on older versions.

### Usage
To target a specific version, add it to your `.bpmnlintrc` file. You do not need to include `recommended` manually, as it is already included.
```JSON
{
  "extends": [
    "plugin:bpmn-rules/camunda-8-7"
  ]
}
```
