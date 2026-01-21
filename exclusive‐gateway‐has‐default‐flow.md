This rule ensures that every Exclusive Gateway (XOR) that branches into multiple paths (i.e. more than one) has a default sequence flow defined.

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |
| Strict      | `warn`  |

### Code example that will trigger the rule
```XML
<bpmn:exclusiveGateway id="Gateway_1u56rij" name="Is Approved?">
  <bpmn:outgoing>Flow_Yes</bpmn:outgoing>
  <bpmn:outgoing>Flow_No</bpmn:outgoing>
</bpmn:exclusiveGateway>
```

### Fixed version of the code
```XML
<bpmn:exclusiveGateway id="Gateway_1u56rij" name="Is Approved?" default="Flow_No">
  <bpmn:outgoing>Flow_Yes</bpmn:outgoing>
  <bpmn:outgoing>Flow_No</bpmn:outgoing>
</bpmn:exclusiveGateway>
```

## See also/Related
[`inclusive-gateway-has-default-flow`](inclusive%E2%80%90gateway%E2%80%90has%E2%80%90default%E2%80%90flow)
