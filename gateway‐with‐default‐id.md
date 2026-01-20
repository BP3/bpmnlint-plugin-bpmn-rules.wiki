This rule ensures that the `bpmn:Gateway` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Gateway_0hdljrh`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `warn`  |

### Code example that will trigger the rule
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:exclusiveGateway id="Gateway_0hdljrh">
  </bpmn:exclusiveGateway>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1s1qrpb" isExecutable="true">
  <bpmn:exclusiveGateway id="Gateway" name="Request Approved?">
  </bpmn:exclusiveGateway>
</bpmn:process>
```

## See also/Related
