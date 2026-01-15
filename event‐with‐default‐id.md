This rule ensures that the `bpmn:Event` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Event_1490aig`).

This error also works for the following event types as well

* Compensation
* Error
* Escalation
* Message
* Signal
* etc

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:boundaryEvent id="Event_1490aig" attachedToRef="Activity">
  </bpmn:boundaryEvent>
</bpmn:process>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:boundaryEvent id="BoundaryEvent" attachedToRef="Activity">
  </bpmn:boundaryEvent>
</bpmn:process>
```
