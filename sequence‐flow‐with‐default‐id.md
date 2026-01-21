This rule ensures that the `bpmn:SequenceFlow` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Flow_0udjkr6`).

BP3 does not believe that it is necessary, nor in most cases useful, to name sequence flows. However, you may have a different opinion and so this rule is provided so that you can check sequence flow IDs if that is something that is important to you.

## Ruleset(s)

| Ruleset       | Level   |
|---------------|---------|
| `recommended` | `off`   |
| `strict`      | `off`   |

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
None.