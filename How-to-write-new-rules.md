This page has details for developing new rules.

## 1. Rule Structure
Every rule is a JavaScript module located in `/rules/`. A rule consists of a `check` function that the linter calls as it "walks" the BPMN tree.


```JavaScript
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

## 2. Developing the Logic
When writing your logic, keep these principles in mind:

- Filter Early: Use `is(node, 'type')` at the top of your `check` function to avoid unnecessary processing.

- Check Attributes: Access properties directly from the `node` object (e.g., `node.name`, `node.id`, `node.default`).

- Extension Elements: For Camunda-specific properties (like Zeebe assignments), iterate through `node.extensionElements.values`.

## 3. Testing Rules
Use the `RuleTester` with `generateFragment` to create lightweight, self-contained tests.

### Test Guidelines
1. Valid Cases: Provide at least one example that passes.

2. Invalid Cases: Provide examples that fail and ensure the `id` or `name` in the `report` matches the `id` or `name` in your XML fragment.

3. Self-Contained: Use `createModdle(generateFragment('...'))`.

### Example Test:

```JavaScript
RuleTester.verify('my-new-rule', rule, {
  valid: [
    {
      name: 'valid case',
      moddleElement: createModdle(generateFragment('<bpmn:task id="Task_1" name="Clean Name" />'))
    }
  ],
  invalid: [
    {
      name: 'invalid case',
      moddleElement: createModdle(generateFragment('<bpmn:task id="Task_Error" name="Task_Error" />')),
      report: [
        {
          id: 'Task_Error',
          message: 'Task should not use a default name'
        }
      ]
    }
  ]
});
```

## 4. Register the Rule
1. Export: Add your rule to `lib/index.js`.
2. Config: Add the rule to the default configuration in `config/bpmnlintrc` (set to `info`, `warn`, or `error`).

[Filipe] The readme is going to be replaced by the wiki
## 5. Update the README
To ensure users can see the current capabilities of the package, you must add the rule to the table in the main `README.md`.
- Location: The "The rules included in this package" table.
- Format: Use backticks for the rule name and provide a concise one-sentence description.

## 6. Create Individual Documentation
Create a dedicated Wiki page - also using Markdown - following the BP3 standard:

Rationale: Explain the business & technical "Why" for the rule.

❌ Code Example: XML snippet of the violation.

✅ Fixed Version: XML snippet of the correction.

Ruleset Table: Specify the default severity level per ruleset (`off` | `info` | `warn` | `error`).
