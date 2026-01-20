This rule ensures that the `bpmn:MessageFlow` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Flow_0qwei4j`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:collaboration id="Collaboration_1u0tsgp">
  <bpmn:messageFlow id="Flow_0qwei4j" sourceRef="Task_1" targetRef="Task_2" />
</bpmn:collaboration>
```

### Fixed version of the code
```XML
<bpmn:collaboration id="Collaboration_1u0tsgp">
    <bpmn:messageFlow id="MessageFlow_Task1_To_Task2" sourceRef="StartProcessActivity" targetRef="Activity_150fsc7" />
</bpmn:collaboration>
```

## See also/Related
