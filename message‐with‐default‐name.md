Some BPMN elements can reference a message to exchange information within the process e.g. `receive tasks`, `intermediate catch events`, `start events`, and `boundary events`, all of which can send or receive information as part of the process flow.

Each BPMN element has a unique element ID, which is editable by the user in the modeler.

<img width="350" height="460" alt="image" src="https://github.com/user-attachments/assets/de77a0a5-e18f-4d37-9d05-fe5f0c505dca" />

In contrast, each <bpmn:message> has its own message ID, which is auto-generated and cannot be changed in the modeler.

<img width="700" height="152" alt="image" src="https://github.com/user-attachments/assets/d90d24e7-ad6e-4d7d-9aa0-b425e9423bba" />

The only part of the message that is user-editable is the message name.

This rule ensures that the `bpmn:Message` element has a manually defined and significant name instead of using auto-generated name (matching the message Id) provided by the modeler (e.g. `Message_316gp6b`).

## Ruleset(s)

| Ruleset           | Level   |
|-------------------|---------|
| All               | `info`  |
| Recommended       | `warn`  |
| Strict            | `error` |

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
