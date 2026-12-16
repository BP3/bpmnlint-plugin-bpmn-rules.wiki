This rule ensures that `bpmn:Activity` and `bpmn:Gateway` elements are assigned meaningful, significant IDs instead of using a Camunda-generated ID.

## Ruleset(s)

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
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity_1w64wtr" name="Review Request">
  </bpmn:task>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity" name="Review Request">
  </bpmn:task>
</bpmn:process>
```

## See also/Related
None.