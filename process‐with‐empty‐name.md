The process name is the human-readable label assigned to a BPMN workflow. By default, when you create a new process, the name is blank. While the process ID is used internally by the engine, the name appears in the Operate dashboard, where workflows such as "Purchase Order Approval" or "Employee Onboarding" are listed, making it important to give the process a descriptive and meaningful value.

## Ruleset(s)

| Ruleset         | Level   |
|-----------------|---------|
| `recommended`   | `info`  |
| `strict`        | `error` |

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
