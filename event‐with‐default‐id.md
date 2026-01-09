This rule ensures that the `bpmn:Event` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Event_1490aig`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity" name="Review Request" />
  <bpmn:boundaryEvent id="Event_1490aig" attachedToRef="Activity">
    <bpmn:timerEventDefinition id="TimerDef_1" />
  </bpmn:boundaryEvent>
</bpmn:process>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity" name="Review Request" />
  <bpmn:boundaryEvent id="BoundaryEvent" attachedToRef="Activity">
    <bpmn:timerEventDefinition id="TimerDef_1" />
  </bpmn:boundaryEvent>
</bpmn:process>
```
