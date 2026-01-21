This rule ensures that the `bpmn:Activity` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Activity_1w64wtr`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `error`  |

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
