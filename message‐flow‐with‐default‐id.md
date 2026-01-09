This rule ensures that the `bpmn:MessageFlow` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Flow_0qwei4j`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1c5cw9j" name="New BPMN diagram" isExecutable="true">
  <bpmn:messageFlow id="Flow_0qwei4j" sourceRef="Task_1" targetRef="Task_2" />
</bpmn:process>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:process id="Process_1c5cw9j" isExecutable="true">
    <bpmn:messageFlow id="MessageFlow_Task1_To_Task2" sourceRef="StartProcessActivity" targetRef="Activity_150fsc7" />
</bpmn:process>
```
