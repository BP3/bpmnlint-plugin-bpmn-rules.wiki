This rule ensures that every Inclusive Gateway (OR) that branches into multiple paths (i.e. more than one) has a default sequence flow defined.

<img width="886" height="285" src="https://github.com/user-attachments/assets/3f4b3490-0921-4248-9b10-3ed4afe77af2" />

<img width="644" height="289" src="https://github.com/user-attachments/assets/20088961-790e-4775-8425-582bb9d4e27b" />

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset       | Level   |
|---------------|---------|
| `recommended` | `info`  |
| `strict`      | `warn`  |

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