This rule ensures that all User Tasks use the native Zeebe User Task implementation rather than the Job Worker implementation. You select the Camunda (Zeebe) User Task as shown

<img width="813" height="431" alt="Image" src="https://github.com/user-attachments/assets/0b7ff749-33ea-4cad-a4ad-5dfefa18ad73" />

In versions up to and including 8.7 the Job Worker implementation was the default. From 8.8 onwards the Job Worker option is flagged as 
being deprecated.

<img width="1727" height="300" alt="Image" src="https://github.com/user-attachments/assets/6504b8d0-8e16-4b15-a222-562bc374b2a4" />

By enforcing "Zeebe User Task" implementation, we ensure consistent behaviour across the platform and full compatibility with Camunda’s native User Task features (like the `zeebe:assignmentDefinition`). 

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `info`      | `info` |
| `8.6`          | `warn`      | `warn` |
| `8.7`          | `error`     | `error` |
| `8.8`          | `error`     | `error` |
| `8.9`          | `error`     | `error` |
| `8.10`(default) | `error`     | `error` |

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