This rule ensures that the `bpmn:SequenceFlow` element is assigned a meaningful technical ID instead of using a Camunda-generated ID (e.g. `Flow_0udjkr6`).

BP3 does not believe that it is necessary, nor in most cases useful, to name sequence flows. However, you may have a different opinion and so this rule is provided so that you can check sequence flow IDs if that is something that is important to you.

<img width="687" height="227" src="https://github.com/user-attachments/assets/5a727fba-24c8-492c-876d-1734531d74da" />

## Ruleset(s)

| Ruleset        | Recommended | Strict |
|----------------|-------------|--------|
| `8.5`          | `off`       | `info` |
| `8.6`          | `off`       | `info` |
| `8.7`          | `off`       | `info` |
| `8.8`          | `off`       | `info` |
| `8.9`          | `off`       | `info` |
| `8.10`(default) | `off`       | `info` |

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