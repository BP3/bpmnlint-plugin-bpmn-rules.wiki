This rule ensures that every Inclusive Gateway (OR) that branches into multiple paths (i.e. more than one) has a default sequence flow defined.

<img width="676" height="248" src="https://github.com/user-attachments/assets/e0245e7c-805c-402f-8748-eb6e24b5543b" />

This example will result in the test failing

<img width="580" height="284" src="https://github.com/user-attachments/assets/7286b140-9a3e-44cf-bdc3-b9385f1094ed" />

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
<bpmn:inclusiveGateway id="Gateway_0knccn5">
  <bpmn:outgoing>Flow_1</bpmn:outgoing>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:inclusiveGateway>
```

### Fixed version of the code
```XML
<bpmn:inclusiveGateway id="Gateway_0knccn5" default="Flow_1dh1e1n"> 
  <bpmn:outgoing>Flow_1dh1e1n</bpmn:outgoing> 
  <bpmn:outgoing>Flow_1sijn6i</bpmn:outgoing> 
</bpmn:inclusiveGateway>
<bpmn:sequenceFlow id="Flow_1dh1e1n" sourceRef="Gateway_0knccn5" targetRef="A" />
<bpmn:sequenceFlow id="Flow_1sijn6i" sourceRef="Gateway_0knccn5" targetRef="B" />
```

## See also/Related
None.