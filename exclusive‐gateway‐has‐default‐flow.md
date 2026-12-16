This rule ensures that every Exclusive Gateway (XOR) that branches into multiple paths (i.e. more than one) has a default sequence flow defined.

<img width="837" height="282" src="https://github.com/user-attachments/assets/0be35cc7-6e00-457b-8abe-c8a636a3bcec" />

This rule will flag the following scenario as failing the test
<img width="711" height="281" src="https://github.com/user-attachments/assets/44507eed-c899-4529-bcb0-20c1a366983b" />

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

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
None.