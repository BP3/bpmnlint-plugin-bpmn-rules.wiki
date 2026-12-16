This rule ensures that the `bpmn:Activity` element is assigned a meaningful technical ID instead of using a Camunda-generated ID (e.g. `Activity_1w64wtr`).

<img width="492" height="151" src="https://github.com/user-attachments/assets/3dcf1aac-136a-49e0-8aca-82ada18b5e1b" />


## Ruleset(s)

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `warn`      | `error` |
| `8.6`          | `warn`      | `error` |
| `8.7`          | `warn`      | `error` |
| `8.8`          | `warn`      | `error` |
| `8.9`          | `warn`      | `error` |
| `8.10`(default) | `warn`      | `error` |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity_1w64wtr" name="Review Request">
  </bpmn:task>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:task id="Activity" name="Review Request">
  </bpmn:task>
</bpmn:process>
```

## See also/Related
None.