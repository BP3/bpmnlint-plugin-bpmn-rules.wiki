This rule ensures that the `bpmn:Process` element is assigned a meaningful technical ID (e.g. `ReviewRequest_Process` or `Process_RequestReview`) instead of using the auto-generated hash provided by the modeler (e.g. `Process_1s1qrpb`).

<img width="931" height="263" src="https://github.com/user-attachments/assets/53841b7b-093f-48cc-b184-8da93411b1ae" />

<img width="953" height="259" src="https://github.com/user-attachments/assets/c5414f59-5e33-4a50-8b1d-937792df3293" />

## Ruleset(s)

| Ruleset           | Level   | Notes |
|-------------------|---------|-------|
| `recommended`     | `info`  |       |
| `strict`          | `error` | BP3 _strongly_ recommends against using default IDs for processes |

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
