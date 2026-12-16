The process name is the human-readable label assigned to a BPMN workflow. By default, when you create a new process, the name is blank. While the process ID is used internally by the engine, the process name appears in the Operate dashboard, making it important to give it a descriptive and meaningful value. A well-chosen name also allows you to filter and quickly locate processes in the Operate dashboard, improving visibility and ease of management.

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/17192052-b1b7-4982-9f39-12a0a10754e3" />

## Ruleset(s)

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `info`      | `error` |
| `8.6`          | `info`      | `error` |
| `8.7`          | `info`      | `error` |
| `8.8`          | `info`      | `error` |
| `8.9`          | `info`      | `error` |
| `8.10`(default) | `info`      | `error` |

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
