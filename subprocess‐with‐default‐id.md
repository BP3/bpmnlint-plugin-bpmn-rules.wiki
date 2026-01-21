This rule ensures that the `bpmn:SubProcess` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Activity_07xqy0u`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `warn`  |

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
