This rule ensures that every User Task has at least one form of assignment defined: an Assignee, Candidate Groups, or Candidate Users.
It is not required for all these fields to be populated every time, it's valid to only have one of them populated.

## Ruleset(s)

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `warn`      | `error` |
| `8.6`          | `warn`      | `error` |
| `8.7`          | `warn`      | `error` |
| `8.8`          | `off`       | `off`   |
| `8.9`          | `off`       | `off`   |
| `8.10`(default) | `off`       | `off`   |

### Code example that will trigger the rule
```XML
<bpmn:userTask id="UserTask_1" name="Review Invoice">
  <bpmn:extensionElements>
    <zeebe:formDefinition formId="invoice-form" />
    </bpmn:extensionElements>
</bpmn:userTask>
```

### Fixed version of the code
```XML
<bpmn:userTask id="UserTask_1" name="Review Invoice">
  <bpmn:extensionElements>
    <zeebe:userTask />
    <zeebe:assignmentDefinition assignee="demo" candidateGroups="accounting" />
  </bpmn:extensionElements>
</bpmn:userTask>
```

## See also/Related
None.