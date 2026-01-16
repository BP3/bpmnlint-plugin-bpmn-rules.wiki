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
|   |-- <rulename>.js
|   |-- ...
|-- test
|   |-- <rulename>.spec.js
|   |-- ...
|-- ...
```

<br/>

## 2. Write the test code using the template for it

A spec file must always include:
- Imports for the helper functions
- The `verifyRule` statement with both the current filename and test specification lists:
  * Valid test specifications
  * Invalid test specifications

<br/>
<br/>

A **valid test specification** must only have a **name** and the **xml fragment** to be tested as follows:

```javascript
{
  name: '<name the valid test>',
  moddleElement: createModdle(
    generateFragment(
      `<bpmn:elementToBeTested>
        ...
      </bpmn:elementToBeTested>`
    )
  )
}
```

<br/>
<br/>

The XML uses template strings to allow for multiple lines and its content is meant to be a copy of the XML element from an actual bpmn model.
The Wiki docs for the existing rules show examples of it, however here's an example:
```xml
<bpmn:businessRuleTask id="Activity_ValidateRequest" name="Validate Request">
  <bpmn:incoming>Flow_0cr44ol</bpmn:incoming>
  <bpmn:outgoing>Flow_193ovze</bpmn:outgoing>
</bpmn:businessRuleTask>
```

<br/>
<br/>

An **invalid test specification** must have both **name** and the **xml fragment** and the **rule report** with an **element id** and the exact **message** that the rule should output:

```javascript
{
  name: '<name the invalid test>',
  moddleElement: createModdle(
    generateFragment(
      `<bpmn:elementToBeTested>
        ...
      </bpmn:elementToBeTested>`
    )
  ),
  report: {
    id: '<element id>',
    message: '<exact message that the rule should output>',
  },
}
```

<br/>
<br/>

The full specification file code must look like the example below:
```javascript
//<rulename>.spec.js

/*================================================================================
 =
 = Licensed Materials - Property of BP3 Global
 =
 =  bpmnlint-plugin-bpmn-rules
 =
 = Copyright © BP3 Global Inc. 2026. All Rights Reserved.
 = This software is subject to copyright protection under
 = the laws of the United States, United Kingdom and other countries.
 =
 =================================================================================*/

//this is the helper that will allow to create xml fragments to use in the tests
const { createModdle } = require('bpmnlint/lib/testers/helper');
//this is a helper function, all tests should use xml fragments instead of full bpmn diagrams
const { verifyRule, generateFragment } = require('./helper');

verifyRule(__filename, {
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
