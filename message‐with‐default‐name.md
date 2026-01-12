This rule ensures that the `bpmn:Message` element has a manually defined, significant Name instead of using auto-generated hash provided by the modeler (e.g. `Message_316gp6b`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:message id="Message_316gp6b" name="Message_316gp6b" />
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:message id="Message_316gp6b" name="OrderCancelled_Message" />
```
