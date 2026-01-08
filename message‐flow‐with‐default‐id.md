This rule ensures that the `bpmn:MessageFlow` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Flow_0qwei4j`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:collaboration id="Collaboration_1u0tsgp">
  <bpmn:participant id="Pool_1" processRef="Process_1" />
  <bpmn:participant id="Pool_2" processRef="Process_2" />
  <bpmn:messageFlow id="Flow_0qwei4j" sourceRef="Task_1" targetRef="Task_2" />
</bpmn:collaboration>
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
