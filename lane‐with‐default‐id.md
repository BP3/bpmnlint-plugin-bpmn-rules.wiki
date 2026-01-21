This rule ensures that the `bpmn:Lane` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Lane_09cnnha`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `off`   |
| Strict      | `info`  |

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
