This rule ensures that the `bpmn:Error` element has a manually defined and significant Name instead of using auto-generated hash provided by the modeler (e.g. `Error_0h09e3l`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `warn`  |
| Strict      | `error`  |

### Code example that will trigger the rule
```XML
<bpmn:error id="Error_0fv8vco" name="Error_16pj7t5" />
```

### Fixed version of the code
```XML
<bpmn:error id="Error_0fv8vco" name="ErrorFailTask" />
```

## See also/Related
