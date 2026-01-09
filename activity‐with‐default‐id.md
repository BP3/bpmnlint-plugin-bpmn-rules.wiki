This rule ensures that the `bpmn:Activity` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Activity_1w64wtr`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity_1w64wtr" name="Review Request">
    <bpmn:incoming>Flow_05k9sm2</bpmn:incoming>
    <bpmn:outgoing>Flow_0xbl4s6</bpmn:outgoing>
  </bpmn:task>
</bpmn:process>
```

### Fixed version of the code that triggers the rule
XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity" name="Review Request">
    <bpmn:incoming>Flow_05k9sm2</bpmn:incoming>
    <bpmn:outgoing>Flow_0xbl4s6</bpmn:outgoing>
  </bpmn:task>
</bpmn:process>
```
