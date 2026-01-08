This rule ensures that the `bpmn:SequenceFlow` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Flow_0udjkr6`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1c5cw9j" isExecutable="true">
  <bpmn:startEvent id="StartEvent_1">
    <bpmn:outgoing>Flow_0udjkr6</bpmn:outgoing>
  </bpmn:startEvent>
  <bpmn:sequenceFlow id="Flow_0udjkr6" sourceRef="StartEvent_1" targetRef="StartProcessActivity" />
  <bpmn:task id="StartProcessActivity" name="Start Process" />
</bpmn:process>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:process id="Process_1c5cw9j" isExecutable="true">
  <bpmn:startEvent id="StartEvent_1">
    <bpmn:outgoing>Flow</bpmn:outgoing>
  </bpmn:startEvent>
  <bpmn:sequenceFlow id="Flow" sourceRef="StartEvent_1" targetRef="StartProcessActivity" />
  <bpmn:task id="StartProcessActivity" name="Start Process" />
</bpmn:process>
```
