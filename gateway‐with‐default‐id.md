This rule ensures that the `bpmn:Gateway` element is assigned a meaningful technical ID instead of using a Camunda-generated ID (e.g. `Gateway_0hdljrh`).

<img width="720" height="213" src="https://github.com/user-attachments/assets/53de36f2-3302-463f-8ee1-b0bbc294dbb7" />

## Ruleset(s)

| Ruleset        | Recommended | Strict |
|----------------|-------------|--------|
| `8.5`          | `info`      | `warn` |
| `8.6`          | `info`      | `warn` |
| `8.7`          | `info`      | `warn` |
| `8.8`          | `info`      | `warn` |
| `8.9`          | `info`      | `warn` |
| `8.10`(default) | `info`      | `warn` |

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
None.