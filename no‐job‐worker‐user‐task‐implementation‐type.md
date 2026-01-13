This rule ensures that all User Tasks use the native Zeebe User Task implementation rather than the Job Worker implementation.

By enforcing "Zeebe User Task" implementation, we ensure consistent behavior across the platform and full compatibility with Camunda’s native User Task features (like the `zeebe:assignmentDefinition`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:userTask id="Activity_JobWorkerUserTask" name="external form">
  <bpmn:extensionElements>
    <zeebe:formDefinition externalReference="" />
  </bpmn:extensionElements>
</bpmn:userTask>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:userTask id="Activity_1mkqbux" name="external form">
  <bpmn:extensionElements>
    <zeebe:userTask /> 
    <zeebe:formDefinition externalReference="" />
  </bpmn:extensionElements>
</bpmn:userTask>
```
