This rule ensures that the `bpmn:Process` element is assigned a meaningful technical ID (e.g. `ReviewRequest_Process` or `Process_RequestReview`) instead of using the auto-generated hash provided by the modeler (e.g. `Process_1s1qrpb`).

## Ruleset(s)

| Ruleset     | Level   | Notes |
|-------------|---------|-------|
| All         | `info`  |       |
| Recommended | `info`  |       |
| Advanced    | `error` | BP3 _strongly_ recommends against using default IDs for processes |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
</bpmn:process>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:process id="ReviewRequest_Process" isExecutable="true">
</bpmn:process>
```