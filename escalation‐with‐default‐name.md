Some BPMN elements can reference an escalation to signal conditions that require attention without terminating the process (e.g. `Escalation Boundary Events`, `Intermediate Throw Events` and `Escalation End Events`) which can trigger escalations to notify other parts of the process.

Each BPMN element has a unique element ID, which can be edited by the user in the modeler, `Event_1jt7tof` in the example below.

<img width="472" height="605" alt="image" src="https://github.com/user-attachments/assets/9d275299-c7c5-4186-8378-acf68af1e7b8" />

In contrast, each `bpmn:escalation` element has its own escalation ID, which is auto-generated and cannot be changed in the modeler, unless in XML mode.

<img width="921" height="37" alt="image" src="https://github.com/user-attachments/assets/3d70a11b-084c-49d5-82b9-3e0c8c760292" />

The only part of a `bpmn:escalation` element that is user-editable in the Modeler is the escalation name.

This rule ensures that the `bpmn:escalation` element has a manually defined, significant Name instead of using auto-generated hash provided by the modeler (e.g. `Escalation_0eb1rq6`).

## Ruleset(s)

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
<bpmn:escalation id="Escalation_0eb1rq6" name="Escalation_0eb1rq6" />
```

### Fixed version of the code
```XML
<bpmn:escalation id="Escalation_0eb1rq6" name="EscalationToManager" />
```

## See also/Related
None.