This rule ensures that the `bpmn:Message` element has a manually defined and significant name instead of using auto-generated name (matching the message Id) provided by the modeler (e.g. `Message_316gp6b`).

## Ruleset(s)

| Ruleset           | Level   |
|-------------------|---------|
| `all`             | `info`  |
| `getting-started` | `warn`  |
| `advanced`        | `error` |

### Code example that will trigger the rule
```XML
<bpmn:message id="Message_316gp6b" name="Message_316gp6b" />
```

### Fixed version of the code
```XML
<bpmn:message id="Message_316gp6b" name="OrderCancelled_Message" />
```

## See also/Related
- [`event-with-default-id`](event%E2%80%90with%E2%80%90default%E2%80%90id)
