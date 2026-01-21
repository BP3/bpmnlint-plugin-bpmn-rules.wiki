This rule ensures that the `bpmn:Participant` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Participant_0gkguwx`).

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `off`   |
| Strict      | `info`  |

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
