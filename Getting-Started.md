This plugin extends the functionality of [bpmnlint](https://github.com/bpmn-io/bpmnlint). Full details of installation can be found on the **bpmnlint** project page, but below is a quick start guide.

# Install bpmnlint
### Prerequisites
node.js

## Instructions

Install [node.js](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm). If you already have node.js installed you can update npm: 

    npm install -g npm@latest

Check versions to confirm successful install:

    node -v
    npm -v

Now install bpmnlint:

    npm install -g bpmnlint 



# Install bpmnlint-plugin-bpmn-rules 
### Prerequisites 
bpmnlint    

## Instructions

Clone [BP3/bpmnlint-plugin-bpmn-rules](https://github.com/BP3/bpmnlint-plugin-bpmn-rules) repo to your working directory.

Install bpmnlint-plugin-bpmn-rules:

    npm install **path_to_bmpnlint-plugin-bpmn-rules_repo** 

For example, this path may look like `/Users/username/Projects/bpmnlint-plugin-bpmn-rules`

# Running bpmnlint

Your working directory requires a .bpmnlintrc file. This contains the rulesets that you can configure to include/exclude the various checks and their related warning levels.

If you don't already have a .bpmnlintrc file, you can run the following to create one:

    bpmnlint --init

To include the BP3 plugin ruleset, you need to add the following to the .bpmnlintrc file:

    {
      "extends": [
        "bpmnlint:recommended", 
        "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
      ]
    }

**To run bpmnlint:**    
Single file:    
`bpmnlint filename.bpmn`

Multiple files:    
`bpmnlint *.bpmn`

## Configuring rulesets
You can include/exclude rules to further customise bpmnlint by adding `"rules":{}` to your .bpmnlintrc file.

For example:  
  
    {
      "extends": [
        "bpmnlint:recommended", 
        "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
      ],
      "rules": {
        "fake-join": "off",
        "global": "error",
        "label-required": "off",
        "no-duplicate-sequence-flows": "off",
        "no-gateway-join-fork": "info",
        "no-implicit-start": "info",
        "no-implicit-end": "info",
        "superfluous-gateway": "error",
        "superfluous-termination": "error",
        "@BP3/bpmnlint-plugin-bpmn-rules/user-task-without-assignment-details": "error",
        "@BP3/bpmnlint-plugin-bpmn-rules/no-job-worker-user-task-implementation-type": "error",
        "@BP3/bpmnlint-plugin-bpmn-rules/variable-name-with-invalid-character": "off"
      }
    }

Each rule can be set to `off`, `info`, and `error` as required. The results will display breaches of each rule that is not set to `off` with a severity of `info` or `error` as per the settings.

**Important:** rules built into bpmnlint (such as `fake-join` above) are referenced by their bare name, but every rule from this plugin must be written with its full prefix, `@BP3/bpmnlint-plugin-bpmn-rules/<rule-name>`, even though the plugin is already included via `extends`. bpmnlint also accepts the shorthand `@BP3/bpmn-rules/<rule-name>`, but this wiki uses the full form throughout. Without the prefix, bpmnlint looks for a core rule of that name and fails with `cannot resolve rule`. The scope is case-sensitive: it must be `@BP3`, not `@bp3`.
     