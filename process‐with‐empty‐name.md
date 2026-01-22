By default, when you create a new process, the name is blank. Where is the name used? Would be good to document where it is used - that makes it much easier to explain why giving it a proper value is necessary.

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
