This rule ensures that every `bpmn:Process` has a version tag (`zeebe:versionTag`) set. A version tag is a human-readable label, e.g. `1.0.0`, that you set in the Modeler under the process's **Version tag** property. Camunda keeps it alongside the deployed process definition, which makes it easier to tell which release of a process a running instance belongs to and to target a specific version, e.g. when calling it from a Call Activity with the binding type `versionTag`.

The rule reports a process that has no version tag, or whose version tag is empty or only whitespace.

This rule is **off** in every predefined ruleset, because not every team versions its processes this way. To use it, turn it on in the `rules` section of your `.bpmnlintrc` file:

```json
{
  "extends": [
    "bpmnlint:recommended",
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
  ],
  "rules": {
    "@BP3/bpmnlint-plugin-bpmn-rules/version-tag-not-set": "warn"
  }
}
```

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset        | Recommended | Strict |
|----------------|-------------|--------|
| `8.5`          | `off`       | `off`  |
| `8.6`          | `off`       | `off`  |
| `8.7`          | `off`       | `off`  |
| `8.8`          | `off`       | `off`  |
| `8.9`          | `off`       | `off`  |
| `8.10`(default) | `off`       | `off`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="ReviewRequest_Process" name="Review Request Process" isExecutable="true">
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="ReviewRequest_Process" name="Review Request Process" isExecutable="true">
  <bpmn:extensionElements>
    <zeebe:versionTag value="1.0.0" />
  </bpmn:extensionElements>
</bpmn:process>
```

## See also/Related

- [`process-with-default-id`](process%E2%80%90with%E2%80%90default%E2%80%90id)
- [`process-with-empty-name`](process%E2%80%90with%E2%80%90empty%E2%80%90name)
