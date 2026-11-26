Writing new rules requires taking a few elements into account:
1. Rule Structure
2. Developing the logic
3. Testing Rules
4. Register the Rule
5. Update the Documentation Wiki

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

## 2. Developing the Logic
When writing your logic, keep these principles in mind:

- Filter Early: Use `is(node, 'type')` or `isAny(node, ['type 1', 'type N'])` at the top of your `check` function to avoid unnecessary processing.

- Check Attributes: Access properties directly from the `node` object (e.g., `node.name`, `node.id`, `node.default`).

- Extension Elements (aka Zeebe Extensions): For Camunda-specific properties (like Zeebe assignments), iterate through `node.extensionElements.values`. Identify each one with `isZeebe()` from `rules/helper.js`, **not** `is()` (see below).

### Zeebe extension elements

How Zeebe extension elements look to a rule depends on how the BPMN was parsed, and rules must handle both:

| | Parsed **without** the Zeebe moddle descriptor (e.g. plain `bpmnlint` CLI) | Parsed **with** it (e.g. Camunda Modeler, camunda-lint) |
|-|-|-|
| Element type | Raw XML tag name, e.g. `zeebe:ioMapping` | Real type, e.g. `zeebe:IoMapping` |
| `zeebe:ioMapping` inputs/outputs | Untyped elements in `$children` | `inputParameters` / `outputParameters` |
| Attributes (`target`, `value`, `assignee`, ...) | Same in both | Same in both |

`is(element, 'zeebe:IoMapping')` only matches the second case, so a rule written with `is()` silently reports nothing in the other one. `rules/helper.js` provides two helpers that work for both:

- `isZeebe(element, 'zeebe:Type')` compares the type case-insensitively.
- `getIoMappingParameters(ioMapping)` returns `{ inputs, outputs }`, whichever way the io-mapping was parsed.

```JavaScript
const { is } = require('bpmnlint-utils');
const { isZeebe, getIoMappingParameters } = require('./helper');

module.exports = function () {
  function check(node, reporter) {
    if (!is(node, 'bpmn:ServiceTask')) return;

    const values = (node.extensionElements && node.extensionElements.values) || [];
    values.forEach((extension) => {
      if (isZeebe(extension, 'zeebe:IoMapping')) {
        const { inputs, outputs } = getIoMappingParameters(extension);
        inputs.forEach((input) => {
          // check input.target, input.source ...
        });
      } else if (isZeebe(extension, 'zeebe:TaskDefinition')) {
        // check extension.type, extension.retries ...
      }
    });
  }
  return { check };
};
```

`is()` and `isAny()` are still right for the BPMN elements themselves (`bpmn:...`), since those are always typed.

Tests for rules like this should run against both parses: see [How to write tests for rules](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/How-to-write-tests-for-rules).

## 3. Testing Rules
See [How to write tests for rules](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki/How-to-write-tests-for-rules)

## 4. Register the Rule
1. Export: Add your rule to `/index.js`.
2. Config: Add the rule to each ruleset configuration that can be used in `.bpmnlintrc` - set the severity to either one of `off`, `info`, `warn`, or `error`.

## 5. Update the Documentation Wiki
Create a dedicated Wiki page - also using Markdown - following the BP3 standard:

Rationale: Explain the business & technical "Why" for the rule.

❌ Code Example: XML snippet of the violation.

✅ Fixed Version: XML snippet of the correction.

Ruleset Table: Specify the default severity level per ruleset (`off` | `info` | `warn` | `error`).
