Writing new rules requires taking a few elements into account:
1. Rule Structure
2. Developing the logic
3. Testing Rules
4. Register the Rule
5. Update the README
6. Create Individual Documentation

## 1. Rule Structure
Every rule is a JavaScript module located in `/rules/`. A rule consists of a `check` function that the linter calls as it "walks" the BPMN tree.

[Joe]
- Do we want to say something about the variables that are passed into the `check` function? 
- Do we want to say something about what the `check` function should return - maybe `true` or `false`?

```JavaScript
// bpmnlint-utils exports both 'is' and 'isAny'
const { is } = require('bpmnlint-utils');

/**
 * Rule description: What does this rule check?
 */

module.exports = function() {
  function check(node, reporter) {
    if (!is(node, 'bpmn:Task')) return;
    // Logic goes here...
  }
  return { check };
};
```

<br/>

## 2. Developing the Logic
When writing your logic, keep these principles in mind:

- Filter Early: Use `is(node, 'type')` or `isAny(node, ['type 1', 'type N'])` at the top of your `check` function to avoid unnecessary processing.

- Check Attributes: Access properties directly from the `node` object (e.g., `node.name`, `node.id`, `node.default`).

- Extension Elements (aka Zeebe Extensions): For Camunda-specific properties (like Zeebe assignments), iterate through `node.extensionElements.values`.

[Joe] Do we want to provide an example?

<br/>

## 3. Testing Rules
See [How to write tests for rules](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/How-to-write-tests-for-rules)

<br/>

## 4. Register the Rule
1. Export: Add your rule to `/index.js`.
2. Config: Add the rule to each ruleset configuration that can be used in `.bpmnlintrc` - set the severity to either one of `off`, `info`, `warn`, or `error`.

<br/><br/>

[Filipe] The readme is to be deprecated and replaced by the Wiki.
## 5. Update the README
To ensure users can see the current capabilities of the package, you must add the rule to the table in the main `README.md`.
- Location: The "The rules included in this package" table.
- Format: Use backticks for the rule name and provide a concise one-sentence description.

<br/>

## 6. Create Individual Documentation
Create a dedicated Wiki page - also using Markdown - following the BP3 standard:

Rationale: Explain the business & technical "Why" for the rule.

❌ Code Example: XML snippet of the violation.

✅ Fixed Version: XML snippet of the correction.

Ruleset Table: Specify the default severity level per ruleset (`off` | `info` | `warn` | `error`).
