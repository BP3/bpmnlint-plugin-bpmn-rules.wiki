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
Clone of [BP3/bpmnlint-plugin-bpmn-rules](https://github.com/BP3/bpmnlint-plugin-bpmn-rules) repo

## Instructions

Install bpmnlint-plugin-bpmn-rules:

    npm install **path_to_bmpnlint-plugin-bpmn-rules** 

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

