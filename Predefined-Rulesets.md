Individually configuring the rules is relatively onerous when getting started.
So, to facilitate new users when getting started a number of predefined rulesets are provided. 

Each ruleset lists both the recommended rules and the level at which they should report, e.g. `error`, `warn`, `info` or `off` to disable the rule altogether.

1. `all` - all rules included 
1. `getting-started` - not too strict and therefore not too noisy - to get you started
1. `advanced` - more strict, more like what regular users should feel comfortable with

| Rule                                        | `all` | `getting-started` | `advanced` |
|---------------------------------------------|-------|-------------------|------------|
| activity-with-default-id                    | warn  | warn              | error      |
| activity-without-type                       | info  | info              | info       |
| artifact-with-default-id                    | off   | off               | off        |
| event-with-default-id                       | info  | info              | warn       |
| error-with-default-name                     | warn  | warn              | error      |
| escalation-with-default-name                | info  | info              | warn       |
| exclusive-gateway-has-default-flow          | info  | info              | warn       |
| gateway-with-default-id                     | info  | info              | warn       |
| lane-with-default-id                        | info  | off               | info       |
| message-flow-with-default-id                | info  | info              | info       |
| message-with-default-name                   | warn  | warn              | error      |
| no-job-worker-user-task-implementation-type | error | error             | error      |
| participant-with-default-id                 | info  | off               | info       |
| process-with-default-id                     | error | error             | error      |
| process-with-default-name                   | warn  | info              | warn       |
| sequence-flow-with-default-id               | info  | off               | info       |
| signal-with-default-name                    | warn  | info              | warn       |
| subprocess-with-default-id                  | info  | info              | warn       |
| user-task-without-assignment-details        | warn  | warn              | error      |
| variable-name-with-invalid-character        | error | warn              | error      |
