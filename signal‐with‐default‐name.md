This rule ensures that the `bpmn:Signal` element has a manually defined and significant name instead of using auto-generated hash provided by the modeler (e.g. `Signal_23t8lvt`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `warn`  |

### Code example that will trigger the rule
```XML
<bpmn:signal id="Signal_23t8lvt" name="Signal_23t8lvt" />
```

### Fixed version of the code
```XML
<bpmn:signal id="Signal_23t8lvt" name="Signal" />
```

## See also/Related
