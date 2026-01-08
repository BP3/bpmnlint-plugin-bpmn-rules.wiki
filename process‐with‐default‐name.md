This rule ensures that the `bpmn:Process` element is assigned a meaningful, descriptive name instead of using the auto-generated hash provided by the modeler (e.g.`Process_1s1qrpb`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
</bpmn:process>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:process id="Process_1s1qrpb" name="Review Request Process" isExecutable="true">
</bpmn:process>
```