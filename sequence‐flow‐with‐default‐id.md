This rule ensures that the `bpmn:SequenceFlow` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Flow_0udjkr6`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `off`   |
| Strict      | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1c5cw9j" isExecutable="true">
  <bpmn:sequenceFlow id="Flow_0udjkr6" sourceRef="StartEvent_1" targetRef="StartProcessActivity" />
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1c5cw9j" isExecutable="true">
  <bpmn:sequenceFlow id="Flow_StartToActivity" sourceRef="StartEvent_1" targetRef="StartProcessActivity" />
</bpmn:process>
```

## See also/Related
