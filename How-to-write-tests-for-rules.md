Writing tests is a critical step to ensure the linter works as intended.
As is, the tests currently leverage the test setup that bpmnlint uses itself.

# Steps required
Once you have a rule you can write the test for it.
The steps are as follows:
1. Create the test specification file
2. Write the test code using the template for it

<br/>

## 1. Create the test specification file

Assuming the rule has the name `<rulename>` in the `rules` directory, create the corresponding test specification by adding a file  named `<rulename>.spec.js` in the `test` directory:

```
bpmnlint-plugin-bpmn-rules
|
|-- rules
|   |-- ruleName.js
|   |-- ...
|-- test
|   |-- ruleName.spec.js
|   |-- ...
|-- ...
```

The content of a spec file should also follow a template:
```javascript
//ruleName.spec.js

/*================================================================================
 =
 = Licensed Materials - Property of BP3 Global
 =
 =  bpmn-rules
 =
 = Copyright © BP3 Global. 2025. All Rights Reserved.
 = This software is subject to copyright protection under
 = the laws of the United States, United Kingdom and other countries.
 =
 =================================================================================*/

//this is the helper that will allow to create xml fragments to use in the tests
const { createModdle } = require('bpmnlint/lib/testers/helper');

//this is a helper function, all tests should use xml fragments instead of full bpmn diagrams
const { verifyRule, generateFragment } = require('helper');

//this is the rule instance
const ruleInstance = require('/rules/ruleName');


verifyRule({
  valid: [
    {
      name: '<name the valid test>',
      moddleElement: createModdle(
        generateFragment(
          `<bpmn:elementToBeTested>
             ...
           </bpmn:elementToBeTested>`
        ))
    },
    // add more valid tests here
  ],
  invalid: [
    {
      name: '<name the invalid test>',
      moddleElement: createModdle(
        generateFragment(
          `<bpmn:elementToBeTested>
             ...
           </bpmn:elementToBeTested>`
        )),
        report: {
          id: '<relevantElementId>',
          message: '<error message that should be reported by the rule>',
        },
    },
    // add more invalid tests here
  ],
});

```
