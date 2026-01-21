This rule ensures that the `bpmn:Process` element is assigned a meaningful, descriptive name instead of using the auto-generated hash provided by the modeler (e.g.`Process_1s1qrpb`).

## Ruleset(s)

| Ruleset       | Level   |
|---------------|---------|
| `all`         | `info`  |
| `recommended` | `info`  |
| `strict`      | `warn`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1s1qrpb" name="Review Request Process" isExecutable="true">
</bpmn:process>
```

## See also/Related

- [`process-with-default-id`](process%E2%80%90with%E2%80%90default%E2%80%90id)
