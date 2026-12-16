Some BPMN elements can reference a message to exchange information within the process e.g. (`Receive Tasks`, `Intermediate Catch Events`, `Boundary Events`), all of which can send or receive information as part of the process flow.

Each BPMN element has a unique element ID, which is editable by the user in the modeler, `Activity_091om6o` in the example below.

<img width="350" height="460" alt="image" src="https://github.com/user-attachments/assets/de77a0a5-e18f-4d37-9d05-fe5f0c505dca" />

In contrast, each `bpmn:message` has its own message ID, which is auto-generated and cannot be viewed or changed in the modeler, unless in XML mode.

<img width="805" height="145" alt="image" src="https://github.com/user-attachments/assets/d5db87dd-7565-4835-9a1e-6d4ab7d0340f" />

The only part of the message that is user-editable in the Modeler UI is the message name.

This rule ensures that the `bpmn:Message` element has a manually defined and significant name instead of using auto-generated name (matching the message ID) provided by the modeler (e.g. `Message_316gp6b`).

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
<bpmn:message id="Message_316gp6b" name="Message_316gp6b" />
```

### Fixed version of the code
```XML
<bpmn:message id="Message_316gp6b" name="OrderCancelled_Message" />
```

## See also/Related
- [`event-with-default-id`](event%E2%80%90with%E2%80%90default%E2%80%90id)
