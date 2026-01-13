This rule ensures that every Exclusive Gateway (XOR) that branches into multiple paths has a Default Sequence Flow defined.

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

### Code example that will trigger the rule
```XML
<bpmn:exclusiveGateway id="Gateway_1u56rij" name="Is Approved?">
  <bpmn:outgoing>Flow_Yes</bpmn:outgoing>
  <bpmn:outgoing>Flow_No</bpmn:outgoing>
</bpmn:exclusiveGateway>
```

### Fixed version of the code that triggers the rule
```XML
<bpmn:exclusiveGateway id="Gateway_1u56rij" name="Is Approved?" default="Flow_No">
  <bpmn:outgoing>Flow_Yes</bpmn:outgoing>
  <bpmn:outgoing>Flow_No</bpmn:outgoing>
</bpmn:exclusiveGateway>
```