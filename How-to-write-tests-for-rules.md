This page has details of how to write tests for rules.

As is, the current test implementations leverage the setup that bpmnlint uses itself.

As such the chosen approach is meant to work using the following combination:
1. Create a rule with <rulename> in the `rules` directory
2. Create the corresponding test by adding a spec file in the `test` directory

It should look like this
```
- bpmnlint-plugin-bpmn-rules
 + rules
   - ruleName.js
   - ...
 + test
   - ruleName.spec.js
   - ...
 ...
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
