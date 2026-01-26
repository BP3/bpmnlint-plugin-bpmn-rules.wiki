This rule ensures that the `bpmn:Event` element is assigned a meaningful Id instead of using the default provided by the modeler (e.g. `Event_1490aig`).

This rule also works for the following event types

* Compensation
* Error
* Escalation
* Message
* Signal
* etc

<img width="601" height="188" src="https://github.com/user-attachments/assets/dcaacead-a6dd-429d-9323-0ad7c95a386e" />



## Ruleset(s)

| Ruleset       | Level   |
|---------------|---------|
| `recommended` | `info`  |
| `strict`      | `warn`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:boundaryEvent id="Event_1490aig" attachedToRef="Activity">
  </bpmn:boundaryEvent>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:boundaryEvent id="BoundaryEvent" attachedToRef="Activity">
  </bpmn:boundaryEvent>
</bpmn:process>
```

## See also/Related

- [`message-with-default-name`](message%E2%80%90with%E2%80%90default%E2%80%90name)
