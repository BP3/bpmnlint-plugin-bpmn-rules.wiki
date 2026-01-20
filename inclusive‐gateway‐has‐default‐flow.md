This rule ensures that every Inclusive Gateway (OR) that branches into multiple paths has a Default Sequence Flow defined.

## Ruleset(s)
For details of rulesets see [Predefined rulesets](Predefined-Rulesets).

| Ruleset           | Level   |
|-------------------|---------|
| `all`             | `info` |
| `getting-started` | `info` |
| `advanced`        | `warn` |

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
[`exclusive-gateway-has-default-flow`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/exclusive%E2%80%90gateway%E2%80%90has%E2%80%90default%E2%80%90flow)
