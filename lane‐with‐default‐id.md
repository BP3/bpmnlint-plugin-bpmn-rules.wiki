This rule ensures that the `bpmn:Lane` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Lane_09cnnha`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:laneSet id="LaneSet_1vj1ghx">
  <bpmn:lane id="Lane_09cnnha">
    <bpmn:flowNodeRef>StartProcessActivity</bpmn:flowNodeRef>
  </bpmn:lane>
  <bpmn:lane id="SwimLane" />
</bpmn:laneSet>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:laneSet id="LaneSet_1vj1ghx">
  <bpmn:lane id="Lane1">
    <bpmn:flowNodeRef>StartProcessActivity</bpmn:flowNodeRef>
  </bpmn:lane>
  <bpmn:lane id="Lane2" />
</bpmn:laneSet>
```
