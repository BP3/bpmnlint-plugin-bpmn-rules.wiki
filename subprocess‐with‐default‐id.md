This rule ensures that the `bpmn:SubProcess` element is assigned a meaningful technical ID instead of using ta Camunda-generated ID (e.g. `Activity_07xqy0u`).

<img width="1049" height="286" src="https://github.com/user-attachments/assets/a84a434f-5497-4f2f-8ab7-cd4dd20d9a33" />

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
<bpmn:process id="Process_1ptltre" isExecutable="true">
  <bpmn:subProcess id="Activity_07xqy0u">
  </bpmn:subProcess>
</bpmn:process>
```

### Fixed version of the code
```XML
<bpmn:process id="Process_1ptltre" isExecutable="true">
  <bpmn:subProcess id="EmbeddedSubprocess">
  </bpmn:subProcess>
</bpmn:process>
```

## See also/Related
None.