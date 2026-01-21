This rule ensures that the `bpmn:Process` element is assigned a meaningful technical ID (e.g. `ReviewRequest_Process` or `Process_RequestReview`) instead of using the auto-generated hash provided by the modeler (e.g. `Process_1s1qrpb`).

<img width="945" height="263" src="https://github.com/user-attachments/assets/120bbf41-8ddc-4e0f-b1a4-7a3c657dc2a3" />

<img width="921" height="254" src="https://github.com/user-attachments/assets/39ce397e-ab67-47c3-b987-c09034a43d67" />

## Ruleset(s)

| Ruleset           | Level   | Notes |
|-------------------|---------|-------|
| All               | `info`  |       |
| Recommended       | `error` |       |
| Strict            | `error` | BP3 _strongly_ recommends against using default IDs for processes |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="ReviewRequest_Process" isExecutable="true">
</bpmn:process>
```

## See also/Related

- [`process-with-default-name`](process%E2%80%90with%E2%80%90default%E2%80%90name)
