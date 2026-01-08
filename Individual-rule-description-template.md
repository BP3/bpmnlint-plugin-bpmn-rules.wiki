# Rule Name

- Rule Description

## Ruleset(s)

| Ruleset     | Level   |
|-------------|---------|
| All         | `info`  |
| Recommended | `info`  |

## Code example(s) that will trigger the rule

- Could just be an XML fragment, or
- Could be a screenshot from Modeler

## Fixed version(s) of the code that triggers the rule

- Could just be an XML fragment, or
- Could be a screenshot from Modeler

-----------

## process-with-default-id
This rule ensures that the `bpmn:Process` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Process_1s1qrpb`).

### Code example that will trigger the rule
XML:
`<bpmn:process id="Process_1s1qrpb" isExecutable="true">`
`</bpmn:process>`

### Fixed version of the code that triggers the rule
XML:
`<bpmn:process id="ReviewRequest_Process" isExecutable="true">`
`</bpmn:process>`

----------
## process-with-default-name
This rule ensures that the `bpmn:Process` element is assigned a meaningful, descriptive name instead of using the auto-generated hash provided by the modeler (e.g.`Process_1s1qrpb`).

### Code example that will trigger the rule
XML:
`<bpmn:process id="Process_1s1qrpb" isExecutable="true">`
`</bpmn:process>`

### Fixed version of the code that triggers the rule
XML:
`<bpmn:process id="Process_1s1qrpb" name="Review Request Process" isExecutable="true">`
`</bpmn:process>`

----------
## lane-with-default-id
This rule ensures that the `bpmn:Lane` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Lane_09cnnha`).

### Code example that will trigger the rule
XML:
`<bpmn:laneSet id="LaneSet_1vj1ghx">`
  `<bpmn:lane id="Lane_09cnnha">`
    `<bpmn:flowNodeRef>StartProcessActivity</bpmn:flowNodeRef>`
  `</bpmn:lane>`
  `<bpmn:lane id="SwimLane" />`
`</bpmn:laneSet>`

### Fixed version of the code that triggers the rule
XML:
`<bpmn:laneSet id="LaneSet_1vj1ghx">`
  `<bpmn:lane id="Lane1">`
    `<bpmn:flowNodeRef>StartProcessActivity</bpmn:flowNodeRef>`
  `</bpmn:lane>`
  `<bpmn:lane id="Lane2" />`
`</bpmn:laneSet>`

-----------
## participant-with-default-id
This rule ensures that the `bpmn:Participant` element is assigned a meaningful technical ID instead of using the auto-generated hash provided by the modeler (e.g. `Participant_0gkguwx`).

### Code example that will trigger the rule
XML:
`<bpmn:collaboration id="Collaboration_1u0tsgp">`
  `<bpmn:participant id="Participant_0gkguwx" processRef="Process_1c5cw9j" />`
`</bpmn:collaboration>`

### Fixed version of the code that triggers the rule
XML:
`<bpmn:collaboration id="Collaboration_1u0tsgp">`
  `<bpmn:participant id="Participant1" name="Participant 1" processRef="Process_1c5cw9j" />`
`</bpmn:collaboration>`
