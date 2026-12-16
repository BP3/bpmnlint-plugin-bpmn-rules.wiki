This rule ensures that the `bpmn:Activity` element is assigned a specialized BPMN type (e.g., bpmn:serviceTask, bpmn:userTask) instead of remaining a generic `bpmn:task`.

This is meant as an alert that an activity might be missing its implementation as often is the case with processes under development/in progress.
If you're happy that your implementation is correct and complete, please feel free to disregard this rule.

<img width="503" height="208" src="https://github.com/user-attachments/assets/902cef6e-f89e-4598-81c2-1b6dd91dfcdb" />


## Ruleset(s)

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `info`      | `info`  |
| `8.6`          | `info`      | `info`  |
| `8.7`          | `info`      | `info`  |
| `8.8`          | `info`      | `info`  |
| `8.9`          | `info`      | `info`  |
| `8.10`(default) | `info`      | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity_0mw9waf" name="Proceed Payment">
  </bpmn:task>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:serviceTask id="Activity_0mw9waf" name="Proceed Payment">
    <bpmn:extensionElements>
      <zeebe:taskDefinition type="payment-service" />
    </bpmn:extensionElements>
  </bpmn:serviceTask>
</bpmn:process>
```

## See also/Related
None.