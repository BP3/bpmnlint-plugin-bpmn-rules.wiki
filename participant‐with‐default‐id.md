This rule ensures that the `bpmn:Participant` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Participant_0gkguwx`).

<img width="910" height="310" src="https://github.com/user-attachments/assets/0ab66896-d27b-4d19-8a42-3c6b4a80c458" />

## Ruleset(s)

| Ruleset       | Level   |
|---------------|---------|
| `recommended` | `off`   |
| `strict`      | `info`  |

### Code example that will trigger the rule
```XML
 <bpmn:collaboration id="Collaboration_1u0tsgp">
  <bpmn:participant id="Participant_0gkguwx" processRef="Process_1c5cw9j" />
</bpmn:collaboration>
```

### Fixed version of the code
```XML
<bpmn:collaboration id="Collaboration_1u0tsgp">
  <bpmn:participant id="Participant1" name="Participant 1" processRef="Process_1c5cw9j" />
</bpmn:collaboration>
```

## See also/Related
None.