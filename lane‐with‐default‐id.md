This rule ensures that the `bpmn:Lane` element is assigned a meaningful technical ID instead of using a placeholder identifier provided by the modeler (e.g. `Lane_09cnnha`).

<img width="833" height="263" src="https://github.com/user-attachments/assets/6258416f-8caa-4572-a13e-fc7b2a156989" />


## Ruleset(s)

| Ruleset        | Recommended | Strict |
|----------------|-------------|--------|
| `8.5`          | `off`       | `warn` |
| `8.6`          | `off`       | `warn` |
| `8.7`          | `off`       | `warn` |
| `8.8`(default) | `off`       | `warn` |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1c5cw9j">
  <bpmn:laneSet id="LaneSet_1vj1ghx">
    <bpmn:lane id="Lane_09cnnha">
      <bpmn:flowNodeRef>StartProcessActivity</bpmn:flowNodeRef>
    </bpmn:lane>
  </bpmn:laneSet>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1c5cw9j">
  <bpmn:laneSet id="LaneSet_1vj1ghx">
    <bpmn:lane id="Lane1">
      <bpmn:flowNodeRef>StartProcessActivity</bpmn:flowNodeRef>
    </bpmn:lane>
  </bpmn:laneSet>
</bpmn:process>

```

## See also/Related
None.