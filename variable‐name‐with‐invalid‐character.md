This rule checks all Zeebe Input/Output Mappings and Script Result Variables for naming violations. It prevents the use of whitespace, operators, and leading numbers.

| | Not allowed | `.` allowed? |
|-|-|-|
| Input/output mapping target | Whitespace, `+ - * / = > ?`, a leading number | Yes, as a path into a nested variable, e.g. `doc.section.field`. Each part of the path is checked: no empty parts (`.team`, `team.`, `a..b`) and no part starting with a number (`doc.1section`). |
| Script result variable | Whitespace, `+ - * / = > ? .`, a leading number | No |

<img width="529" height="318" src="https://github.com/user-attachments/assets/eabc0813-c12b-467f-98d5-48dafc2556a8" />

## Ruleset(s)

| Ruleset        | Recommended | Strict  |
|----------------|-------------|---------|
| `8.5`          | `warn`      | `error` |
| `8.6`          | `warn`      | `error` |
| `8.7`          | `warn`      | `error` |
| `8.8`          | `warn`      | `error` |
| `8.9`          | `warn`      | `error` |
| `8.10`(default) | `warn`      | `error` |

### Code example that will trigger the rule
```XML
<bpmn:serviceTask id="ServiceTask_InvalidIO" name="Process Data">
  <bpmn:extensionElements>
    <zeebe:ioMapping>
      <zeebe:input target="Input Variable" source="=source" />
      <zeebe:output target="total-cost+" source="=result" />
    </zeebe:ioMapping>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

### Fixed version of the code
```XML
<bpmn:serviceTask id="ServiceTask_Valid" name="Process Data">
  <bpmn:extensionElements>
    <zeebe:ioMapping>
      <zeebe:input target="inputVariable" source="=source" />
      <zeebe:output target="total_cost" source="=result" />
      <zeebe:output target="order.totalCost" source="=result" />
    </zeebe:ioMapping>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

## See also/Related
None.