This rule ensures that all User Tasks use the native Zeebe User Task implementation rather than the Job Worker implementation. In versions up to and including 8.7 the Job Worker implementation was the default. From 8.8 onwards the Job Worker option is no longer supported and will result in an error. If you have only started developing processes with versions of Camunda from 8.8 onwards then you can turn this rule `off`.

By enforcing "Zeebe User Task" implementation, we ensure consistent behaviour across the platform and full compatibility with Camunda’s native User Task features (like the `zeebe:assignmentDefinition`).

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset           | Level   |
|-------------------|---------|
| `all`             | `error` |
| `getting-started` | `error` |
| `advanced`        | `error` |

### Code example that will trigger the rule
```XML
<bpmn:userTask id="Activity_JobWorkerUserTask" name="external form">
  <bpmn:extensionElements>
    <zeebe:formDefinition externalReference="" />
  </bpmn:extensionElements>
</bpmn:userTask>
```

### Fixed version of the code
```XML
<bpmn:userTask id="Activity_1mkqbux" name="external form">
  <bpmn:extensionElements>
    <zeebe:userTask /> 
    <zeebe:formDefinition externalReference="" />
  </bpmn:extensionElements>
</bpmn:userTask>
```
## See also/Related
None.