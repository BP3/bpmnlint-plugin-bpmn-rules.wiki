Some BPMN elements can reference a signal to broadcast or catch events across different parts of a process or even between processes (e.g. `Signal Boundary Events`, `Signal Intermediate Throw Events`, `Signal Intermediate Catch Events`, `Signal Start Events` and `Signal End Events`), which can send or receive signals to coordinate process behavior.

Each BPMN element has a unique element ID, which can be edited by the user in the modeler, `Event_0i2fx6p` in the example below.

<img width="474" height="592" alt="image" src="https://github.com/user-attachments/assets/666f660d-ccde-46a7-a201-177db371e021" />

In contrast, each `bpmn:signal` element has its own signal ID, which is auto-generated and cannot be changed in the modeler, unless in XML mode.

<img width="647" height="38" alt="image" src="https://github.com/user-attachments/assets/37b25e42-6013-4eb7-a48f-ae2e34ce3ba7" />

The only part of a `bpmn:signal` element that is user-editablein the Modeler is the signal name.

This rule ensures that the `bpmn:signal` element has a manually defined and significant name instead of using auto-generated hash provided by the modeler (e.g. `Signal_23t8lvt`).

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
<bpmn:signal id="Signal_23t8lvt" name="Signal_23t8lvt" />
```

### Fixed version of the code
```XML
<bpmn:signal id="Signal_23t8lvt" name="Signal" />
```

## See also/Related
