This rule ensures that the `bpmn:Message` element has a manually defined, significant Name instead of using auto-generated name (matching the message Id) provided by the modeler (e.g. `Message_316gp6b`).

## Ruleset(s)

| Ruleset           | Level   |
|-------------------|---------|
| `all`             | `warn`  |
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
- [`event-default-id`](event-with-default-id)