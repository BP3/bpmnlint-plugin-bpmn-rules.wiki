This rule ensures that every Exclusive Gateway (XOR) that branches into multiple paths (i.e. more than one) has a default sequence flow defined.

<img width="583" height="243" src="https://github.com/user-attachments/assets/66a751c7-b38b-4df3-89f3-b920af7a8259" />

<img width="558" height="243" src="https://github.com/user-attachments/assets/01a98bea-2514-4723-b35e-e37699509bc8" />

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset       | Level   |
|---------------|---------|
| `recommended` | `info`  |
| `strict`      | `warn`  |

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