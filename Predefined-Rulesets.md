Individually configuring the rules is relatively onerous when getting started.
So, to facilitate new users a number of predefined rulesets are provided. 

Each ruleset expresses which rules and the level at which they should report, e.g. `error`, `warn`, `info` or `off` to disable the rule altogether. This package has the following pre-defined rulesets

1. `all` - all rules included, really only defined for internal/testing purposes - not meant for users 
1. `recommended` - not too strict and therefore not too noisy - to get you started
1. `strict` - more like what regular users should feel comfortable with

By default it is assumed that you are on the most recent version of Camunda, currently 8.10: `recommended` and `strict` are the same as `camunda-8-10-recommended` and `camunda-8-10-strict`. If you are not on the most recent version then look at [Camunda Versioning](Camunda-Versioning) to tailor the rules that are applied to your version of Camunda.

The table below gives an illustration of how the levels are set for the individual rulesets on Camunda 8.10. For the current levels you should check the contents of the [index.js](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/blob/main/index.js) file in the main repo.

### Illustration

| Rule                                        | `recommended`     | `strict`   | Status/ Note |
|---------------------------------------------|-------------------|------------|--------------|
| activity-with-default-id                    | warn              | error      |              |
| activity-without-type                       | info              | info       |              |
| artifact-with-default-id                    | off               | off        | Deprecated   |
| error-with-default-name                     | warn              | error      |              |
| escalation-with-default-name                | info              | warn       |              |
| event-with-default-id                       | info              | warn       |              |
| exclusive-gateway-has-default-flow          | info              | warn       |              |
| gateway-with-default-id                     | info              | warn       |              |
| inclusive-gateway-has-default-flow          | info              | warn       |              |
| lane-with-default-id                        | off               | info       |              |
| message-flow-with-default-id                | info              | info       |              |
| message-with-default-name                   | warn              | error      |              |
| no-job-worker-user-task-implementation-type | error             | error      | Varies by version, see [Camunda Versioning](Camunda-Versioning) |
| participant-with-default-id                 | off               | info       |              |
| process-with-default-id                     | error             | error      |              |
| process-with-empty-name                     | info              | error      |              |
| sequence-flow-with-default-id               | off               | info       |              |
| signal-with-default-name                    | info              | warn       |              |
| subprocess-with-default-id                  | info              | warn       |              |
| user-task-without-assignment-details        | off               | off        | Varies by version, see [Camunda Versioning](Camunda-Versioning) |
| variable-name-with-invalid-character        | warn              | error      |              |
| version-tag-not-set                         | off               | off        | Opt-in       |
