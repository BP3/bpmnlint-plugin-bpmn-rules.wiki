Using BPMN Lint requires a `.bpmnlintrc` file as described here <ref to Camunda docs>.

Initial `.bpmnlintrc` file

```json
{
  "extends": [
    "bpmnlint:recommended",
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
  ],
  "rules": {
    "@BP3/bpmnlint-plugin-bpmn-rules/artifact-with-default-id": "error",
    "@BP3/bpmnlint-plugin-bpmn-rules/event-with-default-id": "off"
  }
}
```

Notes 

1. 
1. 
1.