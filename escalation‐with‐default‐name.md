This rule ensures that the `bpmn:Escalation` element has a manually defined, significant Name instead of using auto-generated hash provided by the modeler (e.g. `Escalation_0eb1rq6`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `warn`  |

### Code example that will trigger the rule
```XML
<bpmn:escalation id="Escalation_0eb1rq6" name="Escalation_0eb1rq6" />
```

### Fixed version of the code
```XML
<bpmn:escalation id="Escalation_0eb1rq6" name="EscalationToManager" />
```

## See also/Related
