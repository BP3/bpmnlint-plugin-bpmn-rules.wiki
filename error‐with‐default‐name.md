Some BPMN elements can reference an error to signal exceptions within a process (e.g. `Error Boundary Events`, `Throw Events` and `Error End Events`), which can propagate errors to handle process interruptions or alternative flows.

Each BPMN element has a unique element ID, which can be edited by the user in the modeler, `Event_0m8u0lx` in the example below.

<img width="456" height="656" alt="image" src="https://github.com/user-attachments/assets/1352b492-b384-46bb-977c-5ea722548fa6" />


In contrast, each `bpmn:error` element has its own error ID, which is auto-generated and cannot be changed in the modeler, unless in XML mode.

<img width="974" height="32" alt="image" src="https://github.com/user-attachments/assets/282c89a5-fedd-4625-977d-dd921a111907" />

The only part of a bpmn:Error element that is user-editable in the Modeler is the error name.

This rule ensures that the `bpmn:error` element has a manually defined and significant name instead of using auto-generated hash provided by the modeler (e.g. `Error_0h09e3l`).

## Ruleset(s)

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `warn`      | `error` |
| `8.6`          | `warn`      | `error` |
| `8.7`          | `warn`      | `error` |
| `8.8`          | `warn`      | `error` |
| `8.9`          | `warn`      | `error` |
| `8.10`(default) | `warn`      | `error` |

### Code example that will trigger the rule
```XML
<bpmn:error id="Error_0fv8vco" name="Error_16pj7t5" />
```

### Fixed version of the code
```XML
<bpmn:error id="Error_0fv8vco" name="ErrorFailTask" />
```

## See also/Related
None.