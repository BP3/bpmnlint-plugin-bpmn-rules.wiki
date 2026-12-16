This rule ensures that the `bpmn:MessageFlow` element is assigned a meaningful technical ID instead of using a a Camunda-generated ID (e.g. `Flow_0qwei4j`).

<img width="794" height="346" src="https://github.com/user-attachments/assets/97adf180-8af7-4426-8bf4-c0e937b6165d" />

## Ruleset(s)

| Ruleset        | Recommended | Strict |
|----------------|-------------|--------|
| `8.5`          | `info`      | `info` |
| `8.6`          | `info`      | `info` |
| `8.7`          | `info`      | `info` |
| `8.8`          | `info`      | `info` |
| `8.9`          | `info`      | `info` |
| `8.10`(default) | `info`      | `info` |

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
