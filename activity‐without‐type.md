This rule ensures that the `bpmn:Activity` element is assigned a specialized BPMN type (e.g., bpmn:serviceTask, bpmn:userTask) instead of remaining a generic `bpmn:task`.

<img width="503" height="208" src="https://github.com/user-attachments/assets/902cef6e-f89e-4598-81c2-1b6dd91dfcdb" />


## Ruleset(s)

| Ruleset       | Level   |
|---------------|---------|
| `recommended` | `info`  |
| `strict`      | `info` |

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